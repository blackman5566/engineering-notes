# 📡 Analytics Pipeline（Operation Engine + GAScreen）
高可靠度、可恢復、可並行的事件追蹤架構

這份模組是為了解決企業級 App 中「事件分散、漏發、難以追蹤」而設計的。雖然現在已有 Firebase / Segment 等 SDK，但在無法使用外部工具時，我必須自己打造一套穩定、可擴展、可恢復的 Analytics Pipeline。

本文件重點不是展示語法，而是展示我「如何將混亂的追蹤系統收斂成可維護架構」的能力。

---

# 🎯 為什麼需要這個架構？

## 1. 事件分散、難以維護
每個頁面都自己發 log：
- 名稱容易拼錯
- 條件散落多處
- 加一個追蹤需要改 5~10 個不同地方
- 越維護越混亂

## 2. 事件容易遺失（特別是網路不穩 / App 被 kill）
常見情況：
- 使用者離開 App → log 還沒送出
- 送出一半 → callback 沒回
- server timeout → 不知道該重送還是不送

## 3. 多事件併發會互相踩到
一次大量事件送出時可能出現：
- race condition
- 重複發送
- partial send（部分送出）

## 4. 要追蹤畫面時會汙染所有 ViewController
每個 VC 加一行 tracking 程式碼 → 變成技術債。

---

# 🧩 我設計的解決方案（Solution Overview）

## 1️⃣ Log Buffer 與 Persistent Storage
事件分成兩種：

### logObject（待送）
尚未送出的事件。

### logTable（已送但未收到 callback）
服務端未回應 → 下次啟動自動補送。

透過這方式可達成：
- 至少一次送達（At-least-once）
- App Crash / 離開也不會遺失 log

---

## 2️⃣ uniqueID 防重機制
每次送出時，產生一個唯一識別碼：

    let uniqueID = ProcessInfo.processInfo.globallyUniqueString

然後：
- sendLogs[uniqueID] = logs
- uniqueIDTable[uniqueID] = "doing"

透過此方式可避免：
- 重複送出
- 多條併發互相踩到
- 同一事件連續觸發多次

---

## 3️⃣ OperationQueue（併發處理與重試）
我建立了 UfiOperation（繼承自 Operation）：

    - 每批事件一個 Operation
    - maxConcurrentOperationCount = 5
    - 送出成功 → 清理 logTable
    - 送出失敗 → 留著，下次補送

這種架構非常適合：
- Web3 transaction watcher
- pending tx retry
- server event pipeline

---

## 4️⃣ UIViewController + Method Swizzling
透過 swizzling：

    viewWillAppear → gaScreen_viewWillAppear

即可在所有頁面自動插入畫面追蹤。

好處：
- 不用在每個頁面加 tracking
- 寫 UI 的人根本不會碰到 analytics
- 追蹤事件統一集中
- 增加畫面時只需在 switch case 加一行

---

# 🧱 架構圖（Architecture）

    UIViewController（UI）
           │
           ▼
    GAScreen Swizzling Layer
           │
           ▼
    Analytics Router（決定事件名稱）
           │
           ▼
    OperationEngine
           │
    ┌───────────────────────┬─────────────────────┐
    │ logObject（待送）      │ logTable（待 callback） │
    └───────────────────────┴─────────────────────┘
           │
           ▼
    OperationQueue（並發送 + 重試）
           │
           ▼
    Server

---

# 🛠 程式碼做了什麼（高層觀念）

## UfiOperation.swift
- 封裝一次送 log 的完整行為
- 結束時通知 OperationEngine 清理自己的 uniqueID
- 保護併發與生命週期

## UfiGoogleAnalyticsHandle.swift
- 統一包裝「一個事件應該長什麼樣子」
- 決定 log 的格式、欄位等
- 可以集中做額外欄位（token、userID、app version）

## UIViewController+GAScreen.swift
- 用 swizzling 自動插入畫面追蹤
- 所有頁面統一經過同一個路由
- 避免每個 ViewController 到處塞 tracking

---

# 🚀 這個模組帶來的價值（這才是你要呈現的）

## ✔ 1. 事件集中管理，不會發散
所有事件都在 OperationEngine 與 AnalyticsHandle 控制。

## ✔ 2. 不會漏發、不會重複發
儲存表（logObject/logTable）確保「至少一次送達」。

## ✔ 3. 高併發又安全
OperationQueue + uniqueID 保證：
- 不會 race
- 不會互相覆蓋
- 不會雙送

## ✔ 4. ViewController 不會被 tracking 汙染
畫面事件全部由 swizzling 解決。

## ✔ 5. 可長期維護（Maintainability）
無論之後新增多少畫面與事件，架構都能穩定運作。

---

# 🔍 以 2025 的角度回頭看

雖然現在的技術（Combine / Swift Concurrency / Firebase SDK）已經更進步，但：

- 事件集中化  
- 防重複  
- 持久化緩存  
- 至少一次送達  
- 併發安全  
- 利用 runtime 注入行為  

這些都是資深 iOS 工程師才具備的核心能力。

即使程式碼看起來較舊，  
但背後的「系統思維」仍然非常有價值，
也是我至今做 Web3 錢包時仍在使用的原則。

---

# 🏁 結語

這個 Analytics Pipeline 的本質不是「寫 log」，
而是：

**把一個本來會在 App 內四散的行為（事件追蹤），收斂成一個可擴展、可維護、可恢復的架構。**

這是架構工程師的真正價值。  
