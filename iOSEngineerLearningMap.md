# 從 SwiftUI 錢包專案學大型 iOS 架構：我的設計模式筆記

這份文件是我整理給自己的 iOS 架構學習筆記，也可以當成一篇 LinkedIn 分享文的草稿。

我最近在用一個 SwiftUI Wallet 專案，對照大型 Web3 錢包 App 的系統設計，重新理解一件事：

> 大型 iOS 專案真正困難的地方，不是畫面很多，也不是 API 很多，而是「邊界」有沒有切對。

如果邊界沒有切清楚，專案一長大就會變成：

```text
View 直接碰 API
ViewModel 變成上帝物件
每條鏈的規則散在各個畫面
send / fee / transaction / backup 全部互相耦合
改一個功能，炸三個地方
```

但如果邊界切得清楚，大型專案會變成一個可以被理解、可以被替換、可以被擴充的系統。

這份筆記的目的不是炫技，而是把我學到的東西用白話整理出來：

> 一個大型 iOS App，應該怎麼從 UI-driven code，慢慢進化成 domain-driven architecture。

---

## LinkedIn 分享版

我以前以為大型 iOS 專案難在「功能很多」。

後來我在拆 Web3 錢包架構時才發現，真正難的是：

> 每一段邏輯到底應該放在哪裡？

一個錢包 App 看起來只是顯示資產、交易紀錄、送幣、收幣。

但只要開始支援多條鏈，問題馬上變複雜：

- BTC 是 UTXO 模型
- ETH 是 account 模型
- TRON 有 bandwidth / energy
- TON 有 bounceable / account status
- Stellar 有 memo / reserve
- Monero 有 locked balance / node sync
- Token 交易需要 native coin 當 gas
- 不同鏈的 fee、finality、replacement policy 都不同

如果這些規則全部丟進 View 或 ViewModel，專案很快就會失控。

所以大型專案真正要學的，不只是 SwiftUI 怎麼寫，而是這種分層思維：

```text
View
-> ViewModel
-> Service
-> AdapterService
-> AdapterManager
-> Adapter
-> Provider
-> SupportServices / Factory
```

我自己整理後，覺得最重要的是這幾個觀念：

1. View 只負責 render，不負責理解 domain。
2. ViewModel 負責接使用者意圖，但不要變成所有商業邏輯的垃圾桶。
3. Service 負責 use case 狀態，例如 wallet、transaction、send flow。
4. Adapter 把每一個 wallet / chain 包成一致的能力介面。
5. Provider 才是真正懂鏈差異的地方。
6. Factory 把 domain model 轉成 UI 可以顯示的 ViewItem。
7. SupportServices 放可重用的 domain rule，例如 fee、risk、caution、capability。

這個架構最有價值的地方是：

> UI 不需要知道底層是 BTC、ETH、TRON、TON 還是 XMR。
> UI 只需要知道目前 state 是什麼，以及使用者可以做什麼。

這也是我覺得大型專案最值得學的設計模式：

> 把不穩定的外部世界，隔離在清楚的邊界後面。

API 會變、鏈規則會變、節點會壞、交易狀態會延遲、使用者流程會新增，但只要邊界切得好，上層就不需要跟著一起崩壞。

如果你也在做一個逐漸變大的 iOS 專案，我覺得可以先問自己幾個問題：

1. View 裡面是不是有太多商業規則？
2. ViewModel 是不是越來越像 God Object？
3. 外部 API 或 SDK 能不能被替換，而不影響 UI？
4. 狀態是明確的 enum，還是很多 Bool 互相打架？
5. 每個 feature 的能力與限制，是不是被建模成 domain policy？
6. 同一種 UI 行為背後的不同平台規則，有沒有被 Adapter / Provider 隔離？

我現在越來越覺得，iOS 工程師要往更高一層走，不只是學新的 framework，而是要學會：

> 怎麼讓一個 App 在功能變多、規則變多、團隊變大後，仍然可以被理解。

這才是大型專案真正的工程價值。

---

## 這份筆記在講什麼？

這不是一份 SwiftUI 教學，也不是只講怎麼畫畫面。

它比較像是一份「大型 iOS App 架構拆解筆記」。

我會用一個 Web3 錢包 App 當例子，因為錢包很適合拿來學大型系統設計：

- 它有很多畫面：首頁、交易、收款、送款、設定、備份、還原。
- 它有很多 domain：wallet、account、coin、token、chain、fee、transaction、security。
- 它有很多外部依賴：節點、SDK、API、資料庫、keychain。
- 它有很多異步狀態：同步中、失敗、重試、等待確認、交易廣播中。
- 它有很多鏈內差異：每條鏈的規則都不一樣。

所以錢包 App 的難點不是「畫出列表」。

真正難的是：

> 怎麼把複雜的 domain 拆成一層一層可以理解的邊界。

---

## 大型專案的核心問題：邏輯要放在哪裡？

小專案常見寫法是：

```text
View -> ViewModel -> API
```

一開始這樣很快。

但專案變大後，ViewModel 會開始吃進所有東西：

```text
ViewModel
- call API
- parse response
- decide UI text
- handle error
- calculate fee
- check risk
- decide button enabled
- know BTC rule
- know ETH rule
- know XMR sync
- know backup status
```

這種 ViewModel 很快會變成大型專案最難維護的地方。

比較成熟的方向是把責任拆開：

```text
View
-> ViewModel
-> Service
-> AdapterService
-> AdapterManager
-> Adapter
-> Provider
-> SupportServices / Factory
```

這樣不是為了把檔案變多，而是為了讓每一層只回答一種問題。

---

## 系統邊界總覽

我會用這張圖理解整個系統：

```text
View
  負責畫畫面
  不知道鏈細節

ViewModel
  接使用者意圖
  把 Service state 轉成畫面可以綁定的狀態

Service
  管某個 use case 的 domain state
  例如 WalletService / TransactionService / SendService

AdapterService
  管一組 adapter 的組合狀態
  讓 Service 不直接碰 AdapterManager 的細節

AdapterManager
  管 adapter lifecycle
  決定哪些 wallet 要建立、沿用、移除 adapter

Adapter
  單一 wallet 的統一能力外殼
  上層只看 refresh / state / balance / transaction / send capability

Provider
  真正懂鏈規則的地方
  例如 BTC provider / EVM provider / TRON provider / XMR provider

SupportServices
  放可重用的 domain rule
  例如 caution、fee policy、replacement policy、restore policy

Factory
  把 domain model 轉成 UI model
  例如 WalletTransactionRecord -> WalletTransactionViewItem
```

最重要的一句話是：

> View 不應該知道鏈怎麼運作，View 只應該知道現在要顯示什麼。

---

## View 可以學什麼？

### View 只負責 render

SwiftUI 的 View 很容易被寫成：

```swift
Button("Send") {
    if coin == "ETH" {
        // check gas
    } else if coin == "BTC" {
        // check utxo
    } else if coin == "XMR" {
        // check sync
    }
}
```

這種寫法短期很直覺，長期很危險。

因為 View 開始知道太多 domain。

比較好的方向是：

```swift
Button(viewModel.sendTitle) {
    viewModel.onTapSend()
}
.disabled(!viewModel.canSend)
```

View 只關心：

- title 是什麼
- button 能不能按
- loading 要不要顯示
- error 要不要顯示
- 使用者點了什麼

View 不關心：

- ETH gas 怎麼算
- BTC dust 怎麼判斷
- XMR sync 卡在哪
- TON address bounceable 是什麼
- TRON activation 要不要提醒

這就是大型 SwiftUI 專案第一個要學的邊界。

---

## ViewModel 可以學什麼？

### ViewModel 是畫面狀態協調者，不是 domain 宇宙中心

ViewModel 應該回答：

> 這個畫面目前要顯示什麼？使用者做了什麼？我要把意圖交給哪個 service？

ViewModel 不應該回答：

> 每條鏈的底層規則是什麼？每種交易怎麼組？每種 fee 怎麼估？每種節點錯誤怎麼處理？

大型專案裡，ViewModel 如果太胖，通常代表下面幾種問題：

- 沒有 Service 層，所以 use case 狀態全部塞進 ViewModel。
- 沒有 Adapter 層，所以 ViewModel 直接知道鏈差異。
- 沒有 Factory，所以 ViewModel 直接組 UI item。
- 沒有 SupportServices，所以所有 rule 都散在 ViewModel。

健康的 ViewModel 比較像這樣：

```text
ViewModel
- observe Service state
- expose ViewState
- handle user intent
- call Service methods
- route navigation
```

它不需要很聰明。

真正的 domain knowledge 應該往 Service / Adapter / Provider / SupportServices 下沉。

---

## Service 可以學什麼？

Service 是大型專案裡很重要的一層。

它不是 API client，也不是 UI helper。

它比較像：

> 某一個 use case 的狀態中心。

例如：

- `WalletService` 管首頁資產狀態。
- `WalletTransactionsService` 管交易列表與交易詳情狀態。
- `WalletSendService` 管送幣流程狀態。
- `WalletSecurityService` 管安全、備份、restore 相關狀態。

Service 的責任通常是：

- 聚合下層資料
- 管 async refresh
- 管 loading / error / synced state
- 管 use case 的 domain state
- 把複雜流程收斂成上層可消費的狀態

Service 不應該直接 render UI。

它可以知道 domain，但不要知道畫面長什麼樣。

---

## Adapter 為什麼重要？

錢包 App 最大的複雜度之一是「每條鏈都不一樣」。

如果沒有 Adapter，上層會一直寫：

```swift
if coinType == .bitcoin {
    // BTC logic
} else if coinType == .ethereum {
    // EVM logic
} else if coinType == .tron {
    // TRON logic
} else if coinType == .monero {
    // XMR logic
}
```

這種寫法會讓鏈差異到處擴散。

Adapter 的價值是把每條鏈包成一致的能力介面：

```text
WalletAdapter
- refresh()
- state
- balanceData
- transactions
- send capability
- fee capability
- caution
```

上層不需要知道底下是哪條鏈。

上層只需要問：

> 這個 wallet 現在狀態是什麼？它支援什麼？使用者要注意什麼？

這就是大型系統常見的設計模式：

> 用 Adapter 把外部差異隔離起來。

---

## Provider 是什麼？

Adapter 是統一外殼。

Provider 是真正懂鏈內規則的地方。

例如：

```text
BitcoinProvider
- UTXO
- confirmation
- dust
- RBF
- fee rate

EvmProvider
- nonce
- gas limit
- max fee
- priority fee
- token allowance

TronProvider
- bandwidth
- energy
- activation
- native TRX requirement

TonProvider
- bounceable address
- account status
- storage reserve

MoneroProvider
- node sync
- wallet height
- locked balance
- subaddress
```

這些東西不應該散在 ViewModel。

因為這不是 UI 邏輯，這是鏈的 domain knowledge。

Provider 的存在，就是讓每條鏈可以深下去，但上層仍然維持一致。

---

## Factory 可以學什麼？

大型專案裡，Factory 很常被低估。

很多人會覺得 Factory 只是多一層轉換，很麻煩。

但在大型 App 裡，Factory 的價值是：

> 把 domain model 轉成 UI model 的規則集中管理。

例如：

```text
WalletTransactionRecord
-> WalletTransactionViewItem
```

這個轉換可能包含：

- title 怎麼顯示
- subtitle 怎麼組
- 金額顏色怎麼決定
- 狀態文字怎麼顯示
- pending / failed / success 怎麼呈現
- section 怎麼分組
- risk warning 要不要出現

如果沒有 Factory，這些邏輯很容易散在 ViewModel 或 View。

一旦交易狀態變多，畫面就會變得很難維護。

所以 Factory 的本質不是「工廠模式很帥」。

它真正解決的是：

> presentation mapping 不要污染 domain，也不要塞爆 ViewModel。

---

## SupportServices 可以學什麼？

SupportServices 通常放的是可以被多個 use case 重用的 domain rule。

例如：

- `WalletCautionService`
- `WalletCapabilityService`
- `WalletFeePolicyService`
- `WalletTransactionReplacementPolicyService`
- `WalletRestorePolicyService`
- `WalletAddressValidationService`

這些東西很容易被誤放在 ViewModel。

但它們其實是 domain rule。

舉例來說：

```text
Token 不能送，因為 native coin 不足以支付 gas。
```

這不是 UI 邏輯。

UI 只是把原因顯示出來。

真正判斷原因的地方，應該是 domain support service。

---

## State 設計可以學什麼？

大型專案最怕狀態互相矛盾。

例如：

```swift
var isLoading: Bool
var isFailed: Bool
var isSynced: Bool
var isUnsupported: Bool
```

這樣可能出現矛盾狀態：

```text
isLoading = true
isFailed = true
isSynced = true
```

到底現在是 loading、failed 還是 synced？

比較好的方式是用 enum 表達有限狀態：

```swift
enum WalletSyncState {
    case syncing
    case synced
    case failed
    case notSupported
}
```

enum 的好處是：

- 狀態互斥
- 編譯器會提醒 switch 是否完整
- domain 語意更清楚
- UI 不需要猜狀態組合

大型專案裡，好的 state modeling 比寫很多 if else 更重要。

---

## async/await 可以學什麼？

### async 應該放在 Service / Adapter，而不是 View

View 直接呼叫底層 API 會讓 UI 跟資料來源綁死。

比較好的方向是：

```swift
func refresh() async
```

這種 async method 通常放在：

- Service
- AdapterService
- Adapter
- Provider

View 只觸發 intent：

```swift
.task {
    await viewModel.onAppear()
}
```

ViewModel 再交給 Service。

這樣 UI 不需要知道資料從哪裡來，也不需要知道 retry、fallback、node error 怎麼處理。

### 多 wallet refresh 應該並行

錢包首頁通常有很多資產。

如果同步順序是：

```text
先等 BTC
再等 ETH
再等 TRON
再等 XMR
```

使用者會等很久。

所以 AdapterManager 常見做法是用類似 `withTaskGroup` 的方式並行 refresh。

概念是：

```text
BTC refresh  同時跑
ETH refresh  同時跑
TRON refresh 同時跑
XMR refresh  同時跑
```

這是大型 iOS App 很實用的 concurrency pattern。

### MainActor 是 UI state 的安全邊界

Swift Concurrency 裡，UI state 更新要回主執行緒。

所以你會看到：

```swift
@MainActor
```

它不是裝飾品。

它是在告訴系統：

> 這段狀態跟 UI 有關，請在主執行緒保護它。

---

## Production Thinking：大型錢包跟 demo 最大差在哪？

Demo 常常只顯示：

```text
balance = 10
```

但 production wallet 會問：

```text
total balance 是多少？
available balance 是多少？
locked balance 是多少？
reserved balance 是多少？
這個 token 能不能送？
送之前需要 native coin 嗎？
fee 夠不夠？
交易 finality 到哪一階段？
```

這就是大型專案的深度。

### 不是所有 balance 都能花

例如：

- Stellar 有 reserve。
- TON 有 storage reserve。
- Monero 有 locked balance。
- EVM token 需要 native coin 當 gas。
- UTXO 小額可能因 dust 或 fee 不值得花。

所以錢包不能只顯示一個 balance。

它需要拆成：

```text
total
available
locked
reserved
spendable
```

### 不是所有交易都有同一種 finality

BTC、ETH、TRON、TON、XMR 的交易確認邏輯不同。

所以 transaction info 不應該只有：

```text
Success
```

它應該能表達：

- pending
- confirming
- confirmed
- failed
- replaced
- dropped
- reverted
- locked
- finality stage
- confirmation count

這些都是 domain，不是單純 UI 文案。

### 不是所有 send 都只是填 address + amount

真正的 send flow 會遇到：

- 地址格式驗證
- memo / tag 是否必填
- fee estimation
- balance spendability
- native coin requirement
- dust rule
- nonce / sequence
- replacement policy
- broadcast result
- transaction tracking

如果這些都放在一個 SendViewModel，會非常難維護。

所以 send flow 更需要清楚邊界。

---

## 大型專案常見反模式

### 反模式 1：Massive ViewModel

症狀：

```text
一個 ViewModel 幾千行
它知道 API、DB、UI、domain、navigation、error mapping
```

改善方向：

```text
ViewModel -> Service -> Adapter / Provider / Factory
```

### 反模式 2：UI if else 決定 domain

症狀：

```swift
if chain == .tron {
    showEnergyWarning()
}
```

改善方向：

```text
Provider / SupportService 產生 caution
UI 只顯示 caution
```

### 反模式 3：String-driven domain

症狀：

```swift
if status == "success"
```

改善方向：

```swift
enum TransactionStatus {
    case pending
    case confirming
    case confirmed
    case failed
}
```

### 反模式 4：API response 直接進 UI

症狀：

```text
API DTO -> View
```

改善方向：

```text
API DTO -> Domain Model -> ViewItem
```

### 反模式 5：所有鏈都塞在同一個 service

症狀：

```text
WalletService 同時知道 BTC / ETH / TRON / XMR 所有細節
```

改善方向：

```text
WalletService -> Adapter -> Provider
```

---

## 我會怎麼讀這個專案？

如果你是第一次看這種規模的架構，不要從 UI 一路亂點。

我會建議照這個順序看。

### 第一輪：先看首頁資產流

目標是理解 wallet list 怎麼出現。

```text
WalletView
-> WalletViewModel
-> WalletService
-> WalletAdapterService
-> WalletAdapterManager
-> WalletAdapter
-> WalletProvider
```

你要問自己：

- wallet list 從哪裡來？
- balance 從哪裡來？
- sync state 誰負責？
- caution 誰產生？
- View 有沒有知道鏈細節？

### 第二輪：看交易列表流

目標是理解 transaction record 怎麼變成畫面。

```text
TransactionsView
-> WalletTransactionsViewModel
-> WalletTransactionsService
-> WalletTransactionsAdapterService
-> WalletTransactionsAdapter
-> WalletTransactionsProvider
-> WalletTransactionViewItemFactory
```

你要問自己：

- raw transaction 從哪裡來？
- record 在哪裡被標準化？
- status 在哪裡判斷？
- section 在哪裡產生？
- tx info 欄位在哪裡決定？

### 第三輪：看 send flow

目標是理解送幣不是一個畫面，而是一條 domain pipeline。

```text
SendView
-> SendViewModel
-> WalletSendService
-> WalletSendAdapterService
-> WalletSendAdapter
-> WalletSendProvider
-> Fee / Validation / Caution / Broadcast services
```

你要問自己：

- address validation 在哪裡？
- amount validation 在哪裡？
- fee estimation 在哪裡？
- send button enable 的原因是誰決定？
- broadcast 後 transaction 怎麼追蹤？

### 第四輪：看 security / backup / restore

目標是理解安全功能不是設定頁的按鈕，而是 wallet 的生命週期保護。

你要問自己：

- wallet 是怎麼建立的？
- mnemonic / private key / watch address 的邊界在哪？
- backup 狀態誰負責？
- restore policy 怎麼決定？
- sensitive data 有沒有被 UI 直接接觸？

---

## 我從這個專案學到的 iOS 工程能力

### 1. 從畫面思維變成系統思維

以前可能會想：

> 這個頁面要怎麼寫？

現在會開始問：

> 這個 use case 的 state owner 是誰？
> 這個 domain rule 應該在哪一層？
> 這個外部依賴能不能被替換？

這就是工程視角的升級。

### 2. 從 callback 思維變成 state flow 思維

大型 App 不只是 call API 拿 response。

它更像是 state 不斷流動：

```text
external world
-> provider
-> adapter
-> service
-> view model
-> view
```

每一層只拿自己需要的狀態。

### 3. 從功能完成變成 domain 正確

功能完成是：

```text
按 send 可以送出去
```

Domain 正確是：

```text
什麼情況不能送？
為什麼不能送？
fee 怎麼估？
失敗怎麼解釋？
交易 pending 怎麼追蹤？
不同鏈的限制怎麼表達？
```

大型專案真正值錢的是後者。

### 4. 從寫死邏輯變成能力建模

例如不要只寫：

```swift
if wallet.coin == .btc {
    showReplaceButton = true
}
```

更好的方向是：

```text
wallet.capabilities.canReplaceTransaction
```

也就是把功能變成 capability model。

這樣 UI 不用知道為什麼可以，只要知道能不能。

### 5. 從散落錯誤變成明確 policy

大型專案裡很多規則都應該變成 policy。

例如：

- restore policy
- node selection policy
- fee policy
- transaction replacement policy
- backup policy
- address validation policy

Policy 的好處是：

- 規則集中
- 比較好測
- 比較好替換
- UI 不會污染 domain

---

## 如果你也想檢查自己的專案，可以問這些問題

1. View 裡面是不是有商業規則？
2. ViewModel 是不是越來越像所有東西的入口？
3. Service 是不是有清楚的 use case 邊界？
4. 外部 API / SDK 能不能被替換？
5. Domain model 跟 UI model 有沒有分開？
6. State 是不是用 enum 表達，而不是一堆 Bool？
7. 每個錯誤是不是能被使用者理解？
8. 每個功能限制是不是有被建模成 capability / policy？
9. 多平台或多鏈差異是不是被 Adapter / Provider 隔離？
10. 新增一條鏈時，會不會需要改很多 UI？

如果第 10 題答案是「會」，通常代表邊界還不夠乾淨。

---

## 我目前最想帶走的一句話

> 大型專案不是把 code 分很多資料夾，而是把責任切成清楚的邊界。

資料夾只是外表。

真正重要的是：

- 誰擁有 state
- 誰知道 domain
- 誰轉換 presentation
- 誰處理外部依賴
- 誰負責 lifecycle
- 誰決定 capability
- 誰產生 caution

當這些問題都有清楚答案，專案才會真的變得可理解。

---

## 給未來自己的讀法

不要急著一次看懂全部。

大型專案要分輪讀。

第一輪只看資料流：

```text
資料從哪裡來？流到哪裡去？
```

第二輪看責任邊界：

```text
每一層負責什麼？不負責什麼？
```

第三輪看 domain rule：

```text
每條鏈的差異在哪裡被隔離？
```

第四輪看 production detail：

```text
錯誤、同步、fee、finality、backup、restore 怎麼被建模？
```

第五輪才看 UI：

```text
UI 怎麼消費這些 state？
```

因為大型 App 最值得學的，通常不是畫面，而是畫面背後的系統。

---

## 一句 LinkedIn 結尾

我覺得 iOS 工程師要往大型專案能力前進，最重要的不是先追新的框架，而是學會拆問題：

> 哪些是 UI？哪些是 state？哪些是 domain？哪些是外部依賴？哪些是 policy？哪些是 presentation mapping？

當你能回答這些問題，你就不只是會寫畫面，而是開始能設計一個可以長大的 App。
