# 挑戰三：後端驅動與安全防禦（資料圖片簽章防禦）

> 語言：Java　｜　前提：見 `00-背景與規模分析.md`（PROD 等級，10^5~10^6 hot-key QPS）
> 狀態：設計定案（v1）

---

## 本題面對的量級變因

本題的安全設計選擇，幾乎都是被**量級**逼出來的（為什麼 stateless、為什麼 bytes 走 CDN）。

```text
變因 ──影響──> 挑戰三設計重心
│
├─ CPU / 成本（HMAC ×10^6）
│  ├─ 單次 HMAC-SHA256 只要 µs，但 ×10^6 QPS = 吃掉實體核
│  ├─ bytes（高解析衛星圖）不能走後端 → 後端只發簽章 URL，
│  │   實體檔由 CDN / GCS 直送 → 後端只做廉價 crypto，不碰頻寬
│  └─ 簽章演算法選對稱 HMAC 而非非對稱簽章 → CPU 便宜數量級
│
├─ 安全（stateless 是被 QPS 逼出來的）
│  ├─ 驗簽必須 stateless：不查 DB / 不查 Redis
│  │   → 10^6 QPS 下若每次驗簽查 DB = 自我 DDoS
│  └─ 簽章自帶所有驗證所需資訊（path + expiry + sig），伺服器重算比對即可
│
├─ replay attack（簽章合法但被重放）
│  └─ 時間戳 + 短 TTL 窗口 → 壓縮重放面（過期即失效）
│
└─ 一致性（跨國時鐘）
   └─ clock skew：跨國節點驗 TTL 要含容錯窗口（例：允許 ±數十秒漂移）
```

> 關鍵一句：後端驅動簽章 URL 不只是「防盜圖」，更是把**重頻寬（bytes）與重狀態（驗簽查庫）都從後端熱路徑剝離**，讓後端在峰值只做無狀態的廉價雜湊。

---

## 簽章機制設計

### 威脅模型：竄改 Query String 免費盜圖 / 竄改多語系授權

```text
攻擊面
├─ 改 res=low → res=8k：偷升解析度免費下載高畫質雲圖
├─ 改 uid / 訂閱層級：冒用他人授權
├─ 改多語系授權條款內容：竄改法律文字
└─ 重放舊的合法 URL：過期資源再取用
```

### 核心設計：後端生成「完整簽章 URL」，bytes 指向 CDN/GCS

後端授權後產出**整條含簽章的 URL**，前端無從偽造；URL 指向 CDN/GCS，實體檔不經後端。

```text
簽章素材（canonical string，決定「簽什麼」）
└─ method | resourcePath | res | exp(epoch) | uid | kid | (nonce?)
     │
     ▼  sig = Base64Url( HMAC_SHA256( key[kid], canonical ) )
URL:
https://cdn.../tile/{region}/{res}.png?exp=1720170000&uid=42&kid=3&sig=<sig>
```

> 任一參數被改（res/uid/exp…）→ 重算 HMAC 不符 → 403。多語系授權條款同理：把條款版本/雜湊納入 canonical 一起簽，內容被竄改即失效。

### 驗證放在邊緣（CDN/GCS），後端只簽不驗

```text
GET 簽章 URL
   │
   ▼
┌──────────────────────────────┐
│ CDN / GCS 邊緣（stateless）    │
│ 重算 HMAC + 常數時間比對       │  ← 不查 DB / 不回後端
│ 檢查 exp 未過期(含 skew 容忍)  │
├─ match & 未過期 → GCS 直送 bytes
└─ 竄改/過期     → 403，origin 完全沒被碰
```

> GCS Signed URL / CDN Signed URL 原生就是這套 HMAC 機制；把「驗證」整個移出後端，10^6 QPS 下後端 CPU 只花在「簽發」，且簽發本身也只在需要新 URL 時才做。

### Java 骨架（簽發 + 驗證）

```java
final class UrlSigner {
    // kid -> key：至少保留 current + previous 兩把，支援輪替不斷線
    private final Map<Integer, SecretKeySpec> keys;
    private final int activeKid;
    // Mac 建立會配置物件 → thread-local 重用，避免每請求 churn
    private static final ThreadLocal<Mac> MAC =
        ThreadLocal.withInitial(UrlSigner::newHmacSha256);

    String signedUrl(Req r, long ttlSec){
        long exp = Instant.now().getEpochSecond() + ttlSec;
        String canonical = r.method()+"|"+r.path()+"|"+r.res()+"|"+exp+"|"+r.uid()+"|"+activeKid;
        Mac mac = MAC.get();
        mac.init(keys.get(activeKid));
        String sig = base64Url(mac.doFinal(canonical.getBytes(UTF_8)));
        return r.path()+"?exp="+exp+"&uid="+r.uid()+"&kid="+activeKid+"&sig="+sig;
    }
}

// 驗證（跑在邊緣；示意）：stateless、常數時間比對、含 skew 容忍
boolean verify(Params p, long nowSec, long skewSec){
    if (p.exp() + skewSec < nowSec) return false;               // 過期(含容忍)
    var mac = MAC.get(); mac.init(keys.get(p.kid()));           // 依 kid 選 key
    byte[] expect = mac.doFinal(canonicalOf(p).getBytes(UTF_8));
    return MessageDigest.isEqual(expect, base64UrlDecode(p.sig())); // 防時序攻擊
}
```

### 金鑰輪替（kid） / 時鐘 / 重放

```text
金鑰輪替
├─ URL 內帶 kid → 驗證端依 kid 選 key
└─ 保留 current + previous：換金鑰時舊 URL 仍可驗，不中斷 in-flight

時鐘（跨國 clock skew）
├─ exp 用絕對 epoch；驗證端允許 ±skew 容忍(如 30~60s)
└─ 各節點 NTP 同步；TTL 設得 >> 最大 skew

重放（replay）
├─ 短 TTL 壓縮重放窗口（如 60~300s）
└─ 高價值資源可再綁 client IP / 加 nonce
   （nonce 一次性需狀態 → 大流量預設不用，靠短 TTL）
```

---

## 綜合掃描：對 00 檔每一項變因逐條驗收

```text
變因逐條 ──> 本設計是否符合
│
├─【效能/尾延遲】
│  ├─ 簽發：字串組裝 + 一次 HMAC，O(1)                        ✅
│  └─ 驗證移到 CDN 邊緣，後端熱路徑不驗簽                      ✅
│
├─【GC】
│  ├─ Mac thread-local 重用，不每請求 new Mac                 ✅
│  └─ canonical 組裝為主要垃圾源 → 可用預配 buffer/精簡欄位    ✅(注意點)
│
├─【一致性】
│  └─ 跨國 clock skew：exp 絕對 epoch + ±skew 容忍 + NTP       ✅
│
├─【並發控制】
│  └─ 簽發/驗證皆無共享可變狀態 → 天然無鎖                     ✅
│
├─【可用性/韌性】
│  ├─ 驗證 stateless，不依賴 DB/Redis → 這些掛了仍可驗         ✅
│  └─ 金鑰輪替 current+previous，換 key 不斷線                 ✅
│
├─【CPU/成本 ★本題主軸】
│  ├─ 對稱 HMAC 而非非對稱簽章 → CPU 便宜數量級                ✅
│  └─ bytes 交 CDN/GCS，後端不碰重運算/重頻寬                  ✅
│
├─【網路/頻寬 ★本題主軸】
│  └─ 高解析圖由 GCS 直送，後端只回一條 URL                    ✅
│
├─【資料模型】
│  └─ 簽章自帶驗證所需全部欄位(path/res/exp/uid/kid) → 無需查庫 ✅
│
├─【安全 ★本題主軸】
│  ├─ 竄改任一參數 → HMAC 不符 → 403                          ✅
│  ├─ 多語系授權：條款版本/雜湊納入 canonical 一起簽           ✅
│  ├─ replay：短 TTL(+可選 IP 綁定/nonce)                      ✅
│  └─ 驗簽常數時間比對(MessageDigest.isEqual) 防時序攻擊        ✅
│
└─【可觀測性】
   └─ 指標：簽發 QPS、邊緣 403(竄改/過期)率、kid 分布、
       skew 拒絕率                                            ✅
```

---

## 綜合分析

```text
一句話
└─ 「後端驅動簽章 URL」是被量級逼出來的三重剝離
   ├─ 剝離 bytes：大圖交 CDN/GCS，後端不碰頻寬
   ├─ 剝離狀態：驗簽 stateless(不查庫)，靠自帶欄位重算比對
   └─ 剝離驗證：驗證放邊緣，後端只在需要時簽發

為什麼選 HMAC 而非非對稱
└─ 10^6 QPS 下 CPU 是硬約束：對稱 HMAC 比 RSA 簽章便宜數量級
   （代價：驗證端需持有密鑰 → 用「邊緣可信 + kid 輪替」化解）

安全底線
├─ 竄改任一參數即失效（含多語系條款雜湊）
├─ 短 TTL + skew 容忍：擋重放又容忍跨國時鐘
└─ 常數時間比對防時序側信道

唯一注意點（GC）
└─ 熱路徑唯一垃圾源是 canonical 字串組裝 → 精簡欄位/預配 buffer
```

> 備註：若題目要求「真·client 端自行驗證」（client 不信任邊緣），則需改用非對稱簽章（client 持公鑰驗），CPU 成本上升——屬 trade-off，預設採「邊緣可信 + 對稱 HMAC」以符合 10^6 QPS 的 CPU 約束。

---

**文件版本**：v1（設計定案）
**最後更新**：2026-07-05
