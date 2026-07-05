# AI 討論記錄 (ai_log.md)

> 本檔完整記錄與 AI 的所有交談過程與結果，供題目提交後對方檢視協作細節。
> 格式：每輪含「使用者原文（逐字）」＋「AI 動作／產出」。

---

## 2026-07-05

### #1 建立 ai_log.md

**使用者原文：**

> 幫我開一個ai_log.md 且接下來所有討論內容和結果都幫我寫進去

**AI 動作／產出：**

- 建立本檔 `ai_log.md`，作為後續所有交談的持續記錄。
- 說明：AI 為每輪手動追加；若要系統強制自動記錄需設定 hook。

---

### #2 讀題目 + 建立三挑戰檔案 + 展示挑戰一

**使用者原文：**

> 你先看一下題目txt  然後語言部份提醒一下使用java即可
> 看完後你開三個.md檔案分別對應這三個挑戰
>
> 但是內容的部分先不用寫  我們先討論後再寫
>
> 你做完後就可以展示你挑戰一的設計給我看

**AI 動作／產出：**

- 讀 `題目.txt`。題目原文採 .NET 10 / C# 14，依使用者指示語言一律改用 **Java**。
- 題目為「全球極端氣候觀測網動態計費與數據防禦引擎設計」，三大挑戰：
  - 挑戰一：多層級機構分潤計費（世界組織 → 洲際代理 → 國家氣象局 → 訂閱/科研專案），用 Strategy / Decorator 抽離疊加複雜度，避免 if-else 與 N+1 查詢。
  - 挑戰二：突發氣候事件高併發，防快取雪崩（Cache Stampede / Dogpiling）與穿透；分散式鎖 / 提前異步更新 / Redis+Lua 原子性；Redis timeout、NOAUTH 故障的 Retry 與 Fallback。
  - 挑戰三：後端驅動安全 URL，HMAC + 時間戳簽章防止竄改 Query String 盜圖，client 可即時驗證且不重壓 CPU。
- 建立三個 placeholder 檔案（內容待討論定案後補）：
  - `挑戰一-多層級分潤計費.md`
  - `挑戰二-高併發快取防禦.md`
  - `挑戰三-URL簽章防禦.md`

**AI 展示的「挑戰一設計草案」重點：**

- 核心觀念：一條「計費管線」，**Strategy 管『怎麼算』**（PercentageSurchargeRule / FixedAdminFeeRule / MarkupRule 同一 `FeeRule` 介面，消滅 if-else），**List 管線（Decorator 精神）管『疊加順序』**。
- 價格載體 `RateContext { currentAmount, breakdown[] }` 於管線中 fold 流動，逐層 `apply`。
- 不採「純 Decorator 巢狀包裹」，因層級由資料（institutionPath）動態決定、層數不定，改用 runtime 可組裝的 `List<FeeRule>` 管線。
- N+1 解法：費率設定樹「一次性物化進快取」（開機/定時載入 RateConfig），請求帶完整 `institutionPath`，一次記憶體查表拿全部層級設定，命中快取時 0 次 DB／request；設定更新走版本號/TTL 失效。

**AI 提出的三個討論點（待使用者拍板）：**

1. Design Pattern：最終主打 Strategy + List 管線（Decorator 精神）併用，或另補純 Decorator 對照段？
2. Data / 快取：是否要畫出 RateConfig 載入來源（DB → 快取物化樹）與失效策略？（建議要）
3. 產出深度：md 給「設計說明 + 關鍵 Java 骨架 + 虛擬碼」即可，或要可編譯完整專案？（建議前者）

---

### #3 修正 ai_log 記錄格式

**使用者原文：**

> 等等  剛剛ai_log內容錯誤    在於使用者要求部分  這裡應該要把我寫的原文寫進去   這是題目之後提交  對方才會知道我們交談詳細過程   你應該完整的紀錄才對 去修改

**AI 動作／產出：**

- 修正 ai_log.md：使用者要求部分改為**逐字保留原文**（不再只寫摘要），並補上 AI 每輪的產出內容。
- 往後每輪一律以「使用者原文（逐字）＋ AI 動作／產出」格式記錄，確保交談過程可完整回溯。
- 討論尚未定案，三個挑戰 md 仍為 placeholder，等挑戰一討論點拍板後開始寫入。

---

### #4 要求先做題目量級分析（QPS / PROD / 變因）

**使用者原文：**

> 回到剛剛你給我的SD
> 我粗看內容有感覺到很明顯你缺乏題目分析來定位後續回答重點
>
> 1. 你分析QPS等大概會有多高
> 2. 這要當作上PROD等級來寫，不可以當作單純作業設計
> 3. 列出所有面對這級距QPS你會考慮的內容   例如效能 GC 一致性等等   你全部列出並且跟我說明原因
> 4.  分析這些變因對這三題影響

**AI 動作／產出：**

- 承認原挑戰一設計直接跳進 pattern、缺量級地基。補上完整題目分析：
- **QPS 估算（Fermi）**：baseline 5k~10k QPS；區域事件 10^5~3×10^5；全球重大事件峰值 ~10^6。
  - 最關鍵結論：**這不是均勻高 QPS，是 hot-key 讀取放大**——全世界同一秒搶同一把 key。此結論定位三題所有取捨。
  - 設計標的：baseline ~10^4 穩態、吸收 10^5~10^6 hot-key 突刺不打穿 origin、cache hit p99 < 50ms。
- **PROD vs 作業心態**：尾延遲 p99/p999 為命、故障是常態（Redis timeout/NOAUTH）、GC pause=全域尖峰、一致性要講清窗口、hot-key 壓垮單 shard。
- **全變因清單（含原因）**：效能/尾延遲、GC（Java 關鍵，BigDecimal/字串 churn）、一致性、並發控制（single-flight/鎖）、可用性/韌性（Retry/Fallback/斷路器/降級）、CPU/成本（HMAC×10^6、bytes 走 CDN）、網路頻寬、資料模型（熱冷分離、hot-key 分片）、安全（竄改/replay/stateless 驗簽）、可觀測性。
- **變因反打三題**：
  - 挑戰一：計費每筆都跑 → 0 DB/O(1)，N+1 是死刑；BigDecimal 每層 new 會被 GC 咬死 → **改成「管線只在設定變更時算一次，把 institutionPath 塌縮成 memo 有效係數」**，熱路徑退化成查表+乘法；金額用 long 分為單位。
  - 挑戰二：即量級問題本體 → single-flight + logical TTL 非同步預刷 + Redis 故障 fallback/斷路器 + stale-while-revalidate。
  - 挑戰三：HMAC×10^6 → bytes 交 CDN、後端只做廉價 crypto；stateless 驗簽（不查 DB）正是被 QPS 逼出來；時間戳短 TTL 防 replay；跨國 clock skew 容錯。
- 徵詢：是否獨立成 `00-背景與規模分析.md` 當三題共用 §0，或分別塞入各挑戰。
- ⚠ 本輪原本口頭說「會記進 ai_log」但實際漏寫，於 #5 補回。

---

### #5 寫入 md（共用地基 + 各題變因）並補記 ai_log

**使用者原文：**

> 很棒  你幫我把這些內容都寫在.md開頭
> 至於變因對於這三題  就分別寫在這三題內就好
>
> 再來剛剛討論我發現你為什麼沒有寫入ai_log.md  包含這次   兩次都必須補進去

**AI 動作／產出：**

- 建立 `00-背景與規模分析.md`（三題共用地基）：一、QPS 量級估算；二、PROD vs 作業心態；三、全變因清單+原因；四、變因→三題索引。
- 各挑戰 md 開頭補「## 本題面對的量級變因」段（變因如何反打該題）：
  - `挑戰一-多層級分潤計費.md`：QPS/N+1 死刑、GC/BigDecimal→memo 塌縮係數、費率一致性版本快照。
  - `挑戰二-高併發快取防禦.md`：hot-key stampede、single-flight+logical TTL、Redis 故障 Retry/Fallback/斷路器、stale-while-revalidate。
  - `挑戰三-URL簽章防禦.md`：HMAC×10^6→bytes 走 CDN、stateless 驗簽、replay 短 TTL、跨國 clock skew。
- 三份挑戰 md 皆保留「（待補）設計」段，模式/機制細節待後續討論定案再寫。
- 補記 ai_log 漏掉的 #4、#5 兩輪（本次）。

---

### #6 重新設計挑戰一（以 GC 為第一公民）並綜合掃描

**使用者原文：**

> 很棒   回到題目一
> 你剛剛也自己發現了我想提醒你的問題  也就是你沒有考慮到GC
> 現在   你參考.md上剛剛提的面向
>
> 你重新再設計一次給我看   然後注意這個設計必須都詳細掃描上面擬提的所有項目都有沒有符合   並且綜合分析給我

**AI 動作／產出（重新設計挑戰一 v1）：**

- **核心洞察**：三種費用（%加成、×係數、+固定費）都是仿射 `out=a·in+b`；仿射合成仍仿射 → 整條 institutionPath 塌縮成單一 `(A,B)`，`finalAmount = A·baseAmount + B`。此觀察同時解掉 N+1 / GC / CPU。
- **兩平面架構**：
  - BUILD PLANE（冷，設定變更才跑）：Strategy(FeeRule) 消 if-else + 樹狀 root→leaf 累積 `(A,B)`，產出 immutable RateSnapshot。
  - RUNTIME PLANE（熱，10^6 QPS）：一次查表 + 一次乘加，0 DB / 0 alloc / 0 BigDecimal。
- **GC 修正（本題主軸）**：熱路徑零物件配置、金額用 long（分為單位）整數運算、snapshot 不可變常駐長生代無 churn，垃圾只在換版時罕見產生。
- **一致性 / 平滑切換**：不可變 versioned snapshot + volatile 原子換版 + 單筆計費快照隔離 + effectiveFrom 選版 + last-good fallback。
- **誠實取捨**：若法規要求「逐層四捨五入」（rounding 非線性破壞塌縮）→ 改「扁平化 primitive 迷你程式 long[]」逐層 round，仍守 0 DB / 0 GC churn，代價 1 次→k 次整數運算。
- **綜合掃描**：對 00 檔全變因逐條驗收（效能/GC/一致性/並發/韌性/CPU/頻寬/資料模型/安全/可觀測性）皆 ✅，安全項為交棒挑戰三。

**使用者原文（同輪後續）：**

> 看起來內容內沒問題   寫進去題目一吧

**AI 動作／產出：**

- 將以上設計正式寫入 `挑戰一-多層級分潤計費.md`：新增「模式設計」（核心洞察 / 兩平面 / Java 骨架 / 逐層 rounding 變體 / 平滑切換）、「綜合掃描」逐條驗收表、「綜合分析」；狀態由「討論中」改為「設計定案（v1）」。
- 挑戰一完成。挑戰二 / 三仍為「量級變因段 + （待補）設計」，待後續討論。

---

### #7 用同模式直接寫完挑戰二、三

**使用者原文：**

> 接下來你用一樣的模式  直接去寫挑戰二三吧   我這裡先慢慢看你前面寫的內容

**AI 動作／產出（不再逐一等認可，直接設計並寫入）：**

- **挑戰二-高併發快取防禦.md（v1 定案）**：
  - 威脅模型：Stampede/Dogpiling、Penetration、Avalanche。
  - 核心防線：**L1 Caffeine per-JVM**（把單 shard 壓力 10^6→~10^3）+ **邏輯過期永不硬刪**（過期只觸發非同步刷新）+ **single-flight**（同 key 只放一個 loader）。
  - 讀取路徑 box flow：L1 → L2(Redis Lua 原子讀) → single-flight 回源。
  - **Redis+Lua** 原子腳本：一次完成「讀值 + 判邏輯過期 + SET NX 搶鎖」消除 check-then-act 競態；釋放鎖用 Lua 比對 token 防誤刪。
  - 提前異步預刷（事件驅動 + 背景排程），讀者連 stale 都看不到。
  - 穿透：空值快取 + Bloom Filter；雪崩：TTL jitter。
  - **Redis 故障韌性**：Timeout→有界 Retry+backoff+短命令 timeout；NOAUTH→快速失敗+告警（不盲目重試）；Circuit Breaker + Bulkhead；降級給 stale/低解析/有界 503。
  - Java 骨架 + 對 00 全變因逐條掃描 ✅ + 綜合分析。
- **挑戰三-URL簽章防禦.md（v1 定案）**：
  - 威脅模型：改 res 盜高畫質、改 uid 冒用、竄改多語系條款、replay。
  - 核心：後端生成**完整簽章 URL**，canonical = method|path|res|exp|uid|kid，`sig=Base64Url(HMAC_SHA256(key[kid],canonical))`；bytes 指向 CDN/GCS。
  - **驗證放邊緣（CDN/GCS）stateless**：重算 HMAC + 常數時間比對 + exp 檢查，後端只簽不驗；對應 GCS/CDN Signed URL 原生機制。
  - Java 骨架：Mac thread-local 重用避免 GC churn、`MessageDigest.isEqual` 防時序攻擊。
  - 金鑰輪替 kid（current+previous 不斷線）；跨國 clock skew 用絕對 epoch + ±容忍 + NTP；replay 靠短 TTL(+可選 IP/nonce)。
  - 選對稱 HMAC 而非非對稱（CPU 便宜數量級）；備註若要真·client 驗證則需非對稱（trade-off）。
  - 對 00 全變因逐條掃描 ✅ + 綜合分析。
- 三題全部 v1 定案。使用者同時在複閱前面內容。

---
