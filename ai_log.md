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

### #8 挑戰一審閱回饋（三個問題，要求先分析）

**使用者原文：**

> 回到挑戰一 我有幾個問題給你   不一定我是對的   你必須分析給我  先別急著改
> 1. Map<String, long[]>  long[]是mutable  不用改成immutable value 嗎
> 2. snap.table.get(path) 要做miss處理
> 3. 最後我在思考  考慮到金流  是不是審計也要考慮進去

**AI 動作／產出（僅分析，未改檔）：**

- **Q1**：使用者方向對，但理由要修正——`long[]` vs `record` **沒有效能差**（兩者都是一個 heap 物件參考），真正問題是 mutable long[] 破壞「immutable 快照」承諾，金流要靠型別強制不可改。排序：①`record Rate(aScaled,bCents)`（型別即不變性）；②Structure-of-Arrays（pathToIdx+aArr+bArr，物件 N→2，GC/locality 更佳，封裝式不變性）；③維持 long[]=最差。
- **Q2**：正確，是實質缺陷（NPE），且 miss 處置是「金流政策」非補 null：選項 A fail-closed / B 最近已知祖先 fallback（推薦，契合樹狀模型）/ C 一律 base(太粗)。另補 snapshot==null → 503、miss 打 metric。
- **Q3**：真缺口。關鍵：審計絕不上熱路徑；熱路徑只 emit 最小 tuple `{requestId,path,baseCents,finalCents,configVersion,ts}`，逐層 breakdown 靠 (path,configVersion) 決定性重算 → 儲存便宜。configVersion 一物三用（一致性/平滑切換/審計錨點）。另需設定變更審計 + requestId 冪等防重複計費。
- 提醒使用者：Q2 選「祖先 fallback」是商業判斷，若規則為「未開通一律不給價」則應改以 fail-closed 為主。

**使用者原文（同輪後續）：**

> 摁摁  看過了  都依照你想法去改吧   別忘記全部都要更新ai_log.md喔

**AI 動作／產出（挑戰一升 v2 並寫入）：**

- 改 `挑戰一-多層級分潤計費.md`：狀態 v1→v2，加 v2 修訂說明。
- [Q1] Java 骨架 `Map<String,long[]>` → `record Rate(long aScaled,long bCents)` + `Map<String,Rate>`；附 SoA 進一步優化註記。
- [Q2] `price()` 加 snapshot null 檢查(→NotReadyException/503)、`lookup()` 祖先 fallback 迴圈、root miss → UnpricedPathException(fail-closed) + metrics。新增「[Q2] path miss 政策」段。
- [Q3] `price()` 加非同步 `audit.emit(最小 tuple)`；新增「[Q3] 金流審計」段（非同步事件 + 版本重算 breakdown + 設定變更審計 + requestId 冪等）。新增「[Q1] value 不變性」說明段。
- 綜合掃描表新增：一致性(record/冪等)、可用性(miss 政策/503)、資料模型(版本重算)、新增【審計/金流治理】列、可觀測性(miss/審計 lag)。
- 綜合分析補「v2 審閱回饋收斂」段，點出三點咬合（configVersion 一物三用同時強化 Q2 就緒語意）。
- 版本footer → v2。挑戰二、三維持 v1 未受影響。

---

### #9 Codex 文件審閱：資料夾盤點後 review 挑戰二

**使用者原文：**

> 你看資料夾下所有檔案  並且review 挑戰二吧  要詳細喔

**Codex 動作／產出：**

- Codex 先看過資料夾內主要文件脈絡，但本次同步重點只記錄「挑戰二 review」這篇。
- Codex 對 `挑戰二-高併發快取防禦.md` 的整體判斷：主軸正確，而且比單純「用 Redis」成熟；它抓到本質是「過期瞬間的回源收斂 + 基礎設施會抖」。

```text
hot-key 問題
├─ L1 Caffeine: 把 10^6 QPS 擋在各 JVM 內
├─ logical TTL: 避免硬過期瞬間全部 miss
└─ single-flight + Redis lock: 把回源收斂成少數 loader

Redis 會壞
├─ timeout: 有界 retry + breaker
├─ NOAUTH: 快速失敗 + 告警
└─ fallback: stale / low-res / bounded 503
```

**Codex 主要問題：**

- `挑戰二-高併發快取防禦.md` line 62：「過期只觸發非同步刷新，讀者永遠拿得到值」這句需要補 hard TTL / max-stale。不硬過期可以防 stampede，但不能無限給舊資料。極端氣候資料如果刷新任務壞掉、origin 壞掉、Redis 鎖卡住，系統可能持續回一張很舊的「最新圖」。建議拆成：

```text
soft TTL: 例如 5s，過期後可回 stale 並觸發刷新
hard TTL: 例如 60s 或依資料等級設定，超過後不可再稱為 latest
fallback: 改給低解析 / 前一版本標註 staleAge / 有界 503
```

- `挑戰二-高併發快取防禦.md` line 86 / line 88：分散式鎖有 token release，但還缺「防舊寫覆蓋新寫」的 fencing / version 機制。典型情境是 loader A 拿到鎖後跑太久，鎖過期；loader B 拿到新鎖並寫入新資料；A 後完成，可能把舊資料寫回 Redis。釋放鎖 token 只能避免誤刪別人的鎖，不能阻止舊 loader 寫資料。建議寫入時帶 dataVersion / observedVersion / eventTime，只允許 newer data 覆蓋。
- `挑戰二-高併發快取防禦.md` line 125：「主動重算並回填 L1/L2」這句對 L1 需要更精準。L1 Caffeine 是 per-JVM，本機內存不能被中央後端直接可靠回填所有實例。比較合理的說法是：

```text
L2 Redis: 主動回填
L1 Caffeine: 透過 Pub/Sub / message bus 廣播 invalidation 或 prewarm hint
未收到事件的實例: 下一次讀取時 lazy refill
```

- `挑戰二-高併發快取防禦.md` line 53 / line 56：L1 把 Redis 壓力從 10^6 降到 ~10^3 的判斷方向對，但前提要講清楚。這只在 L1 已暖、key 沒被逐出、各實例流量穩定分攤時成立。冷啟動、滾動部署、大量 autoscale 新實例、L1 eviction 都會讓 Redis 短時間承受突刺。建議補 L1 warmup / prewarm / admission policy / maximumSize 這類邊界。
- `挑戰二-高併發快取防禦.md` line 172 / line 175：`byte[] get(String key)` 和 `return e.value` 有兩個隱患。第一，若真的快取高解析圖 bytes，L1 記憶體會爆，且和 line 227「大圖交 CDN」衝突。第二，`byte[]` 是 mutable，呼叫端可能改到 cache 內容。建議明確定義 L1/L2 快取的是 metadata / signed URL / small manifest；若必須 cache bytes，用 read-only buffer 或不可變封裝，不要裸回傳可變陣列。
- `挑戰二-高併發快取防禦.md` line 111：Lua 每次 hit 都 `cjson.decode(v).exp`，在 Redis 熱路徑上有額外 CPU 成本與錯誤風險。L1 擋住多數請求後問題不大，但設計文件可更穩：把 `exp` 放成 Redis Hash 欄位、side key，或把 value header 固定格式化，避免整包 JSON decode。也要說明 decode 失敗時 fail closed 或重建 cache。
- `挑戰二-高併發快取防禦.md` line 179 / line 185：`breaker.isOpen()` 直接 `degrade(key)`，但 degrade 的資料來源與上限沒有定義。它應該優先回 L1 stale，包括超過 soft TTL 但未超過 hard TTL 的資料；若沒有 stale，再回低解析或 503。否則 Redis 短路時，L1 miss 的實例可能立刻進入大量降級錯誤。

**Codex 整體想法：**

- 這份挑戰二最值得保留的是一句定調：這題不是「快取加大」，而是「過期瞬間的回源收斂」。這句直接把答案從入門 TTL cache 拉到 PROD 設計。
- 現在要補強的不是方向，而是幾個分散式系統裡最容易被追問的細節：
  - stale 不能無限。
  - lock 不能只靠 token release。
  - L1 不能假裝可以全域直接回填。
  - cache value 不能和大圖 bytes 混在一起。
- Codex 總結：補完這些後，挑戰二會很穩，甚至比挑戰一更像完整的實戰架構題答案。

---

### #10 Codex 文件審閱：review 挑戰三

**使用者原文：**

> 很棒  接下來去review 挑戰三   然後一樣往下加到ai_log裡面

**Codex 動作／產出：**

- Codex review `挑戰三-URL簽章防禦.md`，重點放在：後端簽章 URL、client/edge 驗證語意、CDN/GCS 可落地性、HMAC canonicalization、key rotation、replay 與 URL 共享風險。
- Codex 對挑戰三的整體判斷：大方向正確，強項是把 bytes、狀態、驗證都從後端熱路徑剝離；但目前有幾個安全設計邊界需要講硬，否則很容易被追問。

```text
挑戰三主軸
├─ 後端只做授權與簽發 URL
├─ 高解析圖 bytes 交 CDN/GCS
├─ 驗簽 stateless，避免 DB/Redis 熱路徑
└─ HMAC + TTL + kid 輪替壓低 CPU 與 replay 風險
```

**Codex 主要問題：**

- `挑戰三-URL簽章防禦.md` line 64 / line 78：文件說「驗證放在 CDN/GCS」且「GCS Signed URL / CDN Signed URL 原生就是這套 HMAC 機制」，這裡要更精準。Cloud CDN signed URL、GCS signed URL、以及自訂 HMAC canonical 並不是同一個可任意混用的機制。若使用雲廠商原生 signed URL，就必須遵守 provider 的 canonical format 與 key 發佈方式；若要驗自訂欄位如 uid、條款 hash、訂閱層級，可能需要 edge function / Cloud Armor / service worker-like edge logic，或把欄位映射進 provider 會簽的 path/query。
- `挑戰三-URL簽章防禦.md` line 33 / line 64 / line 197：題目有「用戶端在接收到資料時能立刻驗證合法性」語意，但文件主線其實是「可信邊緣驗證」，不是 client 離線驗證。HMAC secret 不能給 client，所以 client 無法自己重算 HMAC。需要明確分兩種模式：

```text
模式 A：edge verification（目前主線）
├─ client 拿 URL 去 CDN/GCS
├─ 邊緣驗 HMAC
└─ client 以 200/403 作為合法性結果

模式 B：true client verification
├─ client 持 public key
├─ 後端用 Ed25519/ECDSA/RSA 簽 payload
└─ CPU 成本較高，但 client 可離線驗證
```

- `挑戰三-URL簽章防禦.md` line 53 / line 59：canonical string 與 URL 欄位需要完全對齊。文件 canonical 有 `method | resourcePath | res | exp | uid | kid`，但範例 URL 的 `res` 同時像 path segment 又像簽章欄位。設計要明確規定：每個被簽欄位必須在 URL 中有唯一來源，不能允許 query duplicate、path normalization、大小寫、percent encoding 差異造成簽章繞過或誤拒。
- `挑戰三-URL簽章防禦.md` line 53 / line 62：canonicalization 規則還不夠硬。安全 URL 簽章真正麻煩常在這裡：query 必須排序、只允許 whitelist 參數、排除 `sig` 本身、固定 UTF-8、固定 percent-encoding、禁止 `..` path segment、明確是否簽 host/method。否則不同 proxy/CDN 對 URL 正規化不同，會導致 403 暴增或繞過。
- `挑戰三-URL簽章防禦.md` line 55 / line 59：URL 帶 `uid=42` 有隱私與 cache 問題。URL 會出現在 CDN log、browser history、Referer、監控系統。建議改成不含 PII 的 subject hash、tenant hash、entitlement token，或只簽 subscription tier / entitlement id。若每個 uid 都進 URL，也會讓 CDN cache key 碎片化。
- `挑戰三-URL簽章防禦.md` line 55 / line 121：簽章 URL 本質是 bearer token。把 uid 簽進去只能防竄改，不能防使用者把整條 URL 分享給別人；只要 TTL 未過，拿到 URL 的人仍可用。文件應明講「短 TTL 只能縮短共享/重放窗口」，若要防分享，需要 IP 綁定、session 綁定、signed cookies、或邊緣重新檢查身份，但這些都會增加狀態或誤傷風險。
- `挑戰三-URL簽章防禦.md` line 91 / line 97：簽發骨架每次用字串串接 canonical，且每個 URL 都含 uid。若熱事件時每個 API response 都為不同 user 簽一次，後端仍可能承受 10^6 HMAC/s 與大量字串 allocation。可補：hot resource 以 TTL bucket 預簽、按 entitlement tier 而非 uid 合併簽章、或快取 signed manifest，避免每請求重新組字串。
- `挑戰三-URL簽章防禦.md` line 101 / line 107：驗證骨架缺少 unknown kid / malformed sig / base64 decode fail 的 fail-closed 處理。`keys.get(p.kid())` 若為 null，或 sig 格式錯誤，應直接 403 並記錄原因分類，不應讓 edge/function 噴 5xx。
- `挑戰三-URL簽章防禦.md` line 113 / line 115：key rotation 只寫 current + previous 還不夠。全球 CDN key propagation 需要階段化：先把新 key 發到所有驗證端，確認傳播完成後才開始簽新 kid；old key 至少保留 `maxTTL + skew + propagation delay`；若 key 外洩，要說明 emergency revoke 會讓既有 URL 失效。
- `挑戰三-URL簽章防禦.md` line 121 / line 124：nonce 一次性需要狀態，文件有提到，但可以再補 trade-off：大流量預設不用 nonce，因為會把 stateless 驗簽打回 Redis/DB；只在高價值、低 QPS、需嚴格一次性的資源啟用。
- `挑戰三-URL簽章防禦.md` line 168 / line 170：可觀測性還可以補安全分類：403 要分成 expired、bad signature、unknown kid、malformed URL、skew rejected、policy denied。否則攻擊、clock skew、key rollout 事故會混在一起。

**Codex 整體想法：**

- 這份挑戰三的核心方向是對的：後端不要搬 bytes、不要查庫驗簽、不要把重頻寬放在 API 層，這完全符合 10^6 QPS 的量級約束。
- 需要補硬的是「信任邊界」：到底是 client 驗、edge 驗、還是 GCS/CDN 原生驗。這三者成本與密鑰模型不同，不能混在一句話裡。
- 最重要的安全提醒：signed URL 是 bearer capability。簽章能防竄改，TTL 能縮短 replay，但不能自然防分享。若題目期待「防未授權第三方拿到 URL 後使用」，就必須加 session/IP/edge auth，並承認它會犧牲 stateless 或帶來誤傷。
- Codex 建議優先補三件事：
  - 明確選「edge verification」或「true client verification」。
  - 補 canonicalization 規則與 provider 落地方式。
  - 補 bearer token / key rotation / 403 分類觀測。

---

### #11 依 Codex 挑戰二 review 判斷取捨並修改（升 v2）

**使用者原文：**

> 接下來因為時間有點不構   我直接讓codex幫你code review挑戰二
> 你看來後   直接根據你想法  哪裡要改哪裡不用   你直接去修改挑戰二
> 然後提醒要更新ai_log喔
> 剛剛codex的部分我也請他必須要更新ai_log 所以你要注意要往下加   順序不要亂
> （下附 Codex 挑戰二 review 全文，見 #9）

**AI 判斷（Codex 七點全數採納，無駁回；其中⑥低優先仍做）：**

```text
① hard TTL / max-stale     ✅ 真缺口：氣候資料不能無限給舊 latest
② fencing / version 防舊覆新 ✅ token release 擋不住卡很久的舊 loader
③ L1 跨 JVM 回填            ✅ 原文「回填 L1」不精確 → pub/sub 失效 + lazy refill
④ L1 10^6→10^3 前提         ✅ 補暖機/eviction/autoscale 突刺邊界
⑤ byte[] mutable + 快取大圖  ✅ 改存不可變 manifest，與挑戰三對齊
⑥ Lua cjson.decode 每次 hit  ✅(低優先) 改 Hash 欄位/固定 header
⑦ degrade() 來源與上限未定義  ✅ 定義：L1 stale(<hard)→低解析→有界503
綜效：①②⑤⑥ 合併成統一 CacheEntry/Manifest schema
```

**AI 動作／產出（改 `挑戰二-高併發快取防禦.md` v1→v2）：**

- 新增「統一快取值 schema：CacheEntry/Manifest」段：`{signedUrl, dataVersion, eventTime, softExpAt, hardExpAt}`，不可變、不存大圖 bytes（交 CDN）。
- 新增「三段式新鮮度」：fresh(<soft) → stale(<hard) → expired(≥hard)；讀取路徑 box flow 加入 hard TTL 判斷（expired 視同 miss、不可稱 latest）。
- Lua 重寫：讀用 `HMGET hard/soft/data` 免 cjson.decode（欄位壞→fail-closed 當 miss 重建）；新增「寫回 fencing 腳本」CAS by dataVersion（舊 loader 拒絕覆蓋）。明講「鎖只收斂回源數，version CAS 才是防舊覆新真防線」。
- 「提前異步更新」改為 L1/L2 分開：L2 中央 CAS 回填；L1 走 pub/sub invalidation/prewarm + 未收到事件者靠 soft TTL lazy refill 兜底。
- 新增「L1 暖機與邊界」段：maximumSize + W-TinyLFU admission + prewarm；冷啟/autoscale 突刺由 single-flight 兜底。
- 新增「degrade() 的來源與上限」段 + Java 骨架 `degrade()`：L1 stale(<hard)→低解析(標 degraded)→有界503，且絕不回超 hard 的舊圖。
- Java 骨架 `byte[] get` → `CacheEntry get`（不可變 manifest，禁裸回傳 byte[]）；加三段式新鮮度、CAS 寫回、breaker 短路走定義化 degrade。
- 綜合掃描表、綜合分析同步補上 ①~⑦ 標記與「v2 收斂」段；footer → v2。
- 註：ai_log 內 codex 另有 #10（挑戰三 review），本輪未處理（使用者僅要求改挑戰二）。

---
