# Swift 語法技巧學習地圖

這份不是系統設計筆記。

`iOSEngineerLearningMap.md` 比較偏「大型專案怎麼分層、怎麼切 boundary」。

這份比較偏你現在說的那種感覺：

> 我在大型專案裡看到一小段 Swift 寫法，表面上只是語法糖，但它其實讓整個 app 變得比較穩、比較好維護。

你可以把這份當成「讀 Unstoppable / 讀大型 Swift 專案時，會一直遇到的 Swift 寫法字典」。

---

## 1. 先檢查物件有沒有改變，有變才廣播

這是你提到的重點。

大型 app 很常有這種寫法：

```swift
private var state: SomeState = .empty {
    didSet {
        guard oldValue != state else { return }
        delegate?.didUpdate(state: state)
    }
}
```

白話意思：

1. `state` 是目前畫面或服務的狀態。
2. Swift 的 `didSet` 會在 `state` 被重新指定後自動執行。
3. `oldValue` 是 Swift 幫你保留的「修改前的值」。
4. `guard oldValue != state else { return }` 表示如果新舊狀態一樣，就不要通知外面。
5. 真的有變，才呼叫 `delegate?.didUpdate(...)`。

這種寫法的價值：

- 避免 UI 重複刷新。
- 避免 ViewModel 重複收到一樣的資料。
- 避免 async / timer / network callback 一直觸發無意義更新。
- 讓「狀態變化」變成系統唯一的廣播入口。

你可以把它理解成：

```text
資料真的變了 -> 通知畫面
資料沒變 -> 安靜，不要吵
```

這個技巧通常需要 `SomeState: Equatable`，因為 Swift 要知道兩個 state 能不能比較。

```swift
struct WalletState: Equatable {
    let items: [WalletItem]
    let isLoading: Bool
}
```

如果 `WalletState` 裡面的屬性也都能比較，Swift 通常可以自動合成 `Equatable`。

---

## 2. `guard`：大型專案最常見的防線語法

你會常看到：

```swift
guard let account else {
    return
}
```

或：

```swift
guard oldValue != state else {
    return
}
```

`guard` 的意思不是單純 if。

它的語氣比較像：

> 這個條件不成立，後面就不用走了。

所以它適合用在「入口檢查」。

例如：

```swift
func refresh() async {
    guard let account = accountManager.activeAccount else {
        state = .empty
        return
    }

    state = await service.load(account: account)
}
```

白話：

1. 沒有 account，就不用打 API。
2. 沒有 account，就不用同步錢包。
3. 直接把狀態設成 empty 後離開。

大型專案喜歡 `guard`，因為它可以讓主要邏輯保持在左邊，不會一直巢狀 if。

比較差的寫法：

```swift
if let account = accountManager.activeAccount {
    if account.isEnabled {
        if network.isReachable {
            // 真正邏輯藏很深
        }
    }
}
```

比較乾淨的寫法：

```swift
guard let account = accountManager.activeAccount else { return }
guard account.isEnabled else { return }
guard network.isReachable else { return }

// 真正邏輯在這裡
```

這就是大型 Swift 專案很重要的可讀性技巧。

---

## 3. `private(set)`：外面可以讀，但不能亂改

你會常看到：

```swift
private(set) var state: WalletState = .empty
```

意思是：

- 外部可以讀 `state`。
- 但只有這個 class / struct 內部可以改 `state`。

白話版：

```text
你可以看我的狀態，但你不能從外面亂改我。
```

這在 wallet app 很重要。

例如：

```swift
final class WalletService {
    private(set) var state: WalletServiceState = .empty

    func refresh() async {
        state = await loadState()
    }
}
```

外面只能：

```swift
let currentState = walletService.state
```

但不能：

```swift
walletService.state = .empty // 不允許
```

工程價值：

- 狀態只能由 service 自己控制。
- 不會某個 View 偷偷改掉核心狀態。
- 比較容易追蹤「誰改了 state」。

---

## 4. `weak delegate`：避免 service 和 ViewModel 互相抓住不放

大型 iOS 專案常看到：

```swift
protocol WalletServiceDelegate: AnyObject {
    func didUpdate(state: WalletState)
}

final class WalletService {
    weak var delegate: WalletServiceDelegate?
}
```

`weak` 的意思是：

> 我知道你是誰，但我不擁有你。

如果不用 `weak`，可能會出現 retain cycle。

例如：

```text
ViewModel 擁有 Service
Service 又強持有 ViewModel delegate
兩個互相抓住，誰都釋放不了
```

用 `weak` 後變成：

```text
ViewModel 擁有 Service
Service 只是弱引用 ViewModel
ViewModel 消失時，Service 不會把它硬留住
```

這是 UIKit / SwiftUI 混合大型專案裡非常常見的生命週期技巧。

---

## 5. `final class`：明確告訴 Swift，這個 class 不給繼承

你會常看到：

```swift
final class WalletViewModel: ObservableObject {
}
```

`final` 表示這個 class 不能被繼承。

為什麼大型專案喜歡這樣？

- 意圖清楚：這個型別不是拿來當父類別的。
- 編譯器可以做一點最佳化。
- 減少繼承造成的隱性行為。

大型 Swift 專案通常偏好：

```text
protocol + composition
```

而不是：

```text
一堆 class 繼承來繼承去
```

所以 `final class` 其實是一種設計態度：

> 這個物件有明確責任，不希望別人繼承後偷偷改行為。

---

## 6. `struct` 當 state：用值型別描述畫面狀態

你會常看到：

```swift
struct WalletViewState: Equatable {
    let title: String
    let items: [WalletItem]
    let isLoading: Bool
}
```

為什麼不是 class？

因為 state 通常適合用值型別。

值型別的概念：

```text
每次改狀態，就像產生一份新的快照。
```

這對 UI 很適合。

例如：

```swift
state = WalletViewState(
    title: "Wallet",
    items: items,
    isLoading: false
)
```

這代表畫面現在就是這個樣子。

大型專案裡，這種 state 很常搭配：

```swift
guard oldValue != state else { return }
```

因為 struct + Equatable 很適合比較新舊狀態。

---

## 7. 巢狀型別：把小 model 收在大 model 裡

你會看到類似：

```swift
struct WalletState {
    struct Section: Identifiable {
        let id: String
        let items: [Item]
    }

    struct Item: Identifiable {
        let id: String
        let title: String
    }

    let sections: [Section]
}
```

這不是炫技。

它的意思是：

> `Section` 和 `Item` 是為了 `WalletState` 存在的，不需要丟到全域命名空間。

好處：

- 命名比較乾淨。
- 讀程式的人知道 `WalletState.Item` 是哪個上下文的 Item。
- 不會整個專案到處都是 `Item`, `Section`, `Row`。

這種寫法在大型 Swift 專案很常見。

---

## 8. `Identifiable`：讓 SwiftUI 知道每個 item 是誰

SwiftUI 常見：

```swift
ForEach(viewModel.items) { item in
    Text(item.title)
}
```

這要求 `item` 通常要符合 `Identifiable`。

```swift
struct WalletItem: Identifiable {
    let id: String
    let title: String
}
```

`id` 的用意：

```text
SwiftUI 需要知道這一列和上一輪 render 的哪一列是同一個。
```

如果 id 穩定，SwiftUI 才能正確做：

- 差異更新
- 動畫
- 列表插入刪除
- 避免整個 list 亂刷新

在 wallet app 裡，常見 id 來源：

```text
wallet id
account id
transaction hash
asset id
chain id
```

不要隨便用 `UUID()` 當列表資料 id，除非那個資料真的每次都是新的。

---

## 9. Optional chaining：`delegate?.didUpdate(...)`

這段：

```swift
delegate?.didUpdate(state: state)
```

意思是：

```text
如果 delegate 存在，就呼叫 didUpdate。
如果 delegate 是 nil，就什麼都不做。
```

等價於：

```swift
if let delegate = delegate {
    delegate.didUpdate(state: state)
}
```

大型專案裡這很常見，因為 delegate 通常是 optional。

原因：

- service 可以先被建立。
- ViewModel 之後才接上 delegate。
- ViewModel 消失後，delegate 可能變 nil。

所以 optional chaining 是一種很乾淨的安全呼叫方式。

---

## 10. `@Published private(set)`：View 可以觀察，但不能亂改

SwiftUI ViewModel 很常這樣寫：

```swift
final class WalletViewModel: ObservableObject {
    @Published private(set) var items: [WalletItem] = []
}
```

拆開看：

```swift
@Published
```

代表：

```text
這個值變了，SwiftUI 可以收到更新。
```

```swift
private(set)
```

代表：

```text
外部可以讀，但不能改。
```

所以這個組合的意思是：

```text
畫面可以觀察 items，但只有 ViewModel 自己可以決定 items 怎麼變。
```

這比直接：

```swift
@Published var items: [WalletItem] = []
```

更安全。

因為後者任何外部物件都可能改它。

---

## 11. Factory：把「資料轉畫面」獨立出來

你會看到：

```swift
struct WalletViewItemFactory {
    func viewItem(from wallet: Wallet) -> WalletViewItem {
        WalletViewItem(
            title: wallet.name,
            subtitle: wallet.balanceText
        )
    }
}
```

這不是 Swift 語法糖，但它是 Swift 專案常見搭配。

大型 app 不喜歡 ViewModel 裡面塞滿：

```swift
Text("\(balance) \(symbol)")
```

或：

```swift
if wallet.isSynced { ... }
```

所以會把轉換集中：

```text
Domain Model -> View Item
```

好處：

- ViewModel 比較乾淨。
- View 只吃已經整理好的資料。
- 測試 factory 比測 UI 容易。
- 同一個 domain model 可以有不同呈現方式。

你現在專案裡大量出現 `ViewItemFactory`，就是在學這種模式。

---

## 12. enum 表示有限狀態

例如：

```swift
enum WalletSyncState: Equatable {
    case synced
    case syncing(progress: Double)
    case failed(message: String)
    case notSupported
}
```

這比用一堆 Bool 好很多。

比較差的寫法：

```swift
var isSynced: Bool
var isSyncing: Bool
var isFailed: Bool
var errorMessage: String?
```

問題是可能出現矛盾：

```text
isSynced = true
isFailed = true
```

到底是成功還是失敗？

用 enum 就不會：

```swift
state = .synced
state = .failed(message: "node timeout")
```

同一時間只能是一種狀態。

這是 wallet / transaction / send flow 非常重要的技巧。

---

## 13. enum associated value：狀態自己帶資料

例如：

```swift
enum LoadState {
    case idle
    case loading
    case loaded(items: [WalletItem])
    case failed(error: String)
}
```

這叫 associated value。

白話：

```text
某些狀態本身需要帶資料。
```

例如 failed 要帶錯誤訊息：

```swift
.failed(error: "Network timeout")
```

loaded 要帶結果：

```swift
.loaded(items: items)
```

這樣比下面這種分散變數清楚：

```swift
var isLoading: Bool
var items: [WalletItem]
var error: String?
```

大型專案裡，只要流程有明確狀態機，就很適合 enum。

---

## 14. computed property：把判斷收成語意

例如：

```swift
var isTerminal: Bool {
    switch self {
    case .synced, .failed, .notSupported:
        return true
    case .syncing, .connecting:
        return false
    }
}
```

這叫 computed property。

它不是存一個值，而是每次被讀取時即時計算。

好處是呼叫端可以寫：

```swift
if syncState.isTerminal {
    // 停止 loading
}
```

而不是每個地方都寫：

```swift
switch syncState {
case .synced, .failed, .notSupported:
    ...
case .syncing, .connecting:
    ...
}
```

工程價值：

- 判斷邏輯集中。
- 呼叫端語意清楚。
- 未來 enum 多一個 case，只要改這裡。

---

## 15. Extension：把同一個型別的能力分區整理

你會看到：

```swift
extension WalletTokenDetailView {
    private var headerCard: some View { ... }
    private var actionSection: some View { ... }
}
```

這不是必要語法，但大型 SwiftUI 檔案很常這樣整理。

用途：

- 主 `body` 保持乾淨。
- 子 view 分區。
- helper function 收在同一個型別底下。

例如：

```swift
struct WalletTokenDetailView: View {
    var body: some View {
        VStack {
            headerCard
            actionSection
            transactionsSection
        }
    }
}

extension WalletTokenDetailView {
    private var headerCard: some View { ... }
}
```

讀起來比較像文章：

```text
body 先講頁面結構
extension 再講每塊怎麼畫
```

---

## 16. `@ViewBuilder`：讓一個屬性可以回傳多種 View

SwiftUI 裡常看到：

```swift
@ViewBuilder
private var content: some View {
    if isLoading {
        ProgressView()
    } else {
        List(items) { item in
            Text(item.title)
        }
    }
}
```

如果沒有 `@ViewBuilder`，Swift 會比較嚴格地要求 return 型別一致。

`@ViewBuilder` 的白話：

```text
這裡可以根據條件組出不同 View，SwiftUI 幫我包起來。
```

大型 SwiftUI 頁面常用它來切：

- loading view
- empty view
- content view
- error view

---

## 17. `some View`：不暴露實際 View 型別

你會看到：

```swift
private var header: some View {
    VStack {
        Text("Wallet")
    }
}
```

`some View` 的意思是：

```text
我會回傳某種 View，但你不用知道精確型別。
```

因為 SwiftUI 的實際型別可能非常長：

```text
ModifiedContent<VStack<TupleView<...>>, ...>
```

用 `some View` 可以讓 API 很乾淨。

但要注意：同一個 `some View` scope 裡，Swift 還是希望最後能推導出穩定型別。

所以常搭配 `@ViewBuilder` 處理 if/else。

---

## 18. `Task { await ... }`：從同步世界進入 async 世界

SwiftUI 裡常看到：

```swift
.task {
    await viewModel.refresh()
}
```

意思是 View 出現時，啟動一個 async 任務。

或：

```swift
Button("Refresh") {
    Task {
        await viewModel.refresh()
    }
}
```

Button action 本身不是 async，所以要用 `Task` 包起來。

白話：

```text
按鈕是同步事件，但裡面要做非同步工作，所以開一個 Task。
```

Wallet app 很常需要 async：

- 查餘額
- 同步交易
- 算 fee
- 廣播交易
- 查 node 狀態

---

## 19. `@MainActor`：保證 UI 相關程式在主執行緒

你會看到：

```swift
@MainActor
final class WalletViewModel: ObservableObject {
}
```

意思是：

```text
這個 ViewModel 的狀態更新應該在主執行緒做。
```

SwiftUI 更新 UI 必須在 main thread。

所以 ViewModel 很適合標 `@MainActor`。

如果不標，async callback 回來時可能在背景執行緒改 `@Published`，就會出現警告或不穩。

---

## 20. Closure injection：把行為當參數傳進去

你會看到：

```swift
func makeView(onTap: @escaping () -> Void) -> some View {
    Button("Tap", action: onTap)
}
```

或 service 裡：

```swift
func syncState(source: TransactionSource, resolver: (TransactionSource) -> WalletSyncState?) -> WalletSyncState {
    resolver(source) ?? .notSupported
}
```

這種寫法的意思是：

```text
這個物件不需要知道細節，只需要知道「要用的時候呼叫這個 closure」。
```

好處：

- 降低耦合。
- 測試時可以丟假的 closure。
- 不一定要建立很大的 dependency。

大型專案裡，closure 很常拿來處理：

- callback
- filter
- map
- resolver
- action handler

---

## 21. `map`, `compactMap`, `filter`：集合轉換語法

大型 Swift 專案裡，你會一直看到：

```swift
let viewItems = wallets.map { wallet in
    factory.viewItem(wallet: wallet)
}
```

白話：

```text
把每個 wallet 轉成 view item。
```

`compactMap`：

```swift
let addresses = wallets.compactMap { wallet in
    wallet.address
}
```

意思是：

```text
轉換後如果是 nil，就丟掉。
```

`filter`：

```swift
let enabledWallets = wallets.filter { wallet in
    wallet.isEnabled
}
```

意思是：

```text
只留下符合條件的元素。
```

這些語法是 Swift 的日常工具，但大型專案會大量用它們組資料流。

---

## 22. `Dictionary(uniqueKeysWithValues:)`：把陣列轉成查表

例如：

```swift
let map = Dictionary(uniqueKeysWithValues: wallets.map { wallet in
    (wallet.id, wallet)
})
```

結果：

```text
[String: Wallet]
```

好處是之後查 wallet 很快：

```swift
let wallet = map[walletId]
```

大型 wallet app 很常需要這個：

- wallet id -> wallet
- chain id -> adapter
- source -> sync state
- transaction hash -> record

注意：`uniqueKeysWithValues` 要求 key 不能重複。

如果 key 可能重複，要改用分組或自己處理衝突。

---

## 23. `defer`：離開 scope 前一定執行

你可能會看到：

```swift
isLoading = true
defer { isLoading = false }

try await service.load()
```

`defer` 的意思是：

```text
不管中間成功、失敗、return，離開這個 scope 前都會執行。
```

它很適合處理：

- loading reset
- lock unlock
- resource cleanup

例如：

```swift
func refresh() async {
    isLoading = true
    defer { isLoading = false }

    do {
        state = try await service.load()
    } catch {
        state = .failed
    }
}
```

這樣就不容易忘記把 loading 關掉。

---

## 24. `Result` / `do-catch`：錯誤不要只靠 optional

Swift 有明確錯誤處理：

```swift
do {
    let result = try await service.send()
    state = .sent(result)
} catch {
    state = .failed(error.localizedDescription)
}
```

大型 wallet app 很需要錯誤語意，因為失敗原因很多：

- node timeout
- insufficient fee
- invalid address
- nonce too low
- mempool reject
- user cancelled

如果全部只回傳 `nil`，你會不知道到底失敗在哪。

所以 domain service 通常會盡量把錯誤轉成可理解的狀態。

---

## 25. 型別別名與小型 value object

有時你會看到專案建立小 struct：

```swift
struct TransactionSource: Hashable {
    let id: String
}
```

看起來多此一舉，為什麼不用 `String`？

因為 `String` 太泛用。

```swift
func load(source: String)
```

你不知道 source 是：

- chain id
- wallet id
- token id
- address
- tx hash

改成：

```swift
func load(source: TransactionSource)
```

語意就清楚很多。

大型專案會用很多小型 value object 來避免參數傳錯。

---

## 26. `Hashable`：讓型別可以當 Dictionary key 或 Set 成員

例如：

```swift
struct TransactionSource: Hashable {
    let id: String
}
```

這樣你就可以：

```swift
var states: [TransactionSource: WalletSyncState]
```

或：

```swift
let uniqueSources = Set(sources)
```

在 wallet app 裡，很多東西都需要查表或去重，所以 `Hashable` 很常見。

---

## 27. `CaseIterable`：讓 enum 可以被列出來

例如：

```swift
enum TransactionFilter: CaseIterable {
    case all
    case incoming
    case outgoing
}
```

就可以：

```swift
ForEach(TransactionFilter.allCases, id: \.self) { filter in
    Text(filter.title)
}
```

這很適合：

- filter tabs
- settings options
- fee speed options
- language options
- theme options

---

## 28. `switch` 搭配 enum：比 if else 更適合 domain rule

例如：

```swift
switch wallet.kind {
case .utxo:
    return utxoPolicy()
case .evm:
    return evmPolicy()
case .monero:
    return moneroPolicy()
}
```

這比：

```swift
if wallet.kind == .utxo { ... }
else if wallet.kind == .evm { ... }
else if wallet.kind == .monero { ... }
```

更適合 domain。

原因：

- enum 新增 case 時，Swift 會提醒你 switch 沒處理完。
- 可讀性比較像規則表。
- 對鏈家族這種有限分類特別好。

---

## 29. `default` 不一定是好事

有些人 switch 很愛寫：

```swift
switch chain {
case .bitcoin:
    ...
default:
    ...
}
```

但大型 domain code 裡，`default` 有時會降低安全性。

例如之後新增：

```swift
case monero
```

如果 switch 有 default，編譯器不會提醒你補 Monero。

所以 domain-critical code 有時更喜歡明確列出：

```swift
switch chain {
case .bitcoin:
    ...
case .ethereum:
    ...
case .monero:
    ...
}
```

這樣新增 case 時會爆 compile error，逼你補規則。

這不是壞事，這是安全網。

---

## 30. `localized` extension：讓字串翻譯看起來像屬性

你會看到：

```swift
"wallet.title".localized
```

這通常是專案自己寫的 extension。

概念大概是：

```swift
extension String {
    var localized: String {
        NSLocalizedString(self, comment: "")
    }
}
```

所以：

```swift
"wallet.title".localized
```

等於：

```swift
NSLocalizedString("wallet.title", comment: "")
```

這種寫法就是你說的「語法糖衣」。

它讓呼叫端變短，但要注意：

- key 打錯，可能顯示 key 本身。
- 大型專案最好讓 localization key 有規則。
- 複數、格式化字串要小心。

---

## 31. `Color(hex:)`：用 extension 包掉重複轉換

你會看到：

```swift
Color(hex: 0xF39C12)
```

這通常也是 extension。

目的：

```text
不要每次寫顏色都重複拆 RGB。
```

大型 UI code 常用 extension 把常見轉換變簡潔。

但要記得：extension 應該讓語意變清楚，不是把複雜邏輯藏到看不見。

---

## 32. `@StateObject` vs `@ObservedObject`

SwiftUI 很重要。

```swift
@StateObject private var viewModel = WalletViewModel()
```

意思：

```text
這個 View 擁有這個 ViewModel 的生命週期。
```

```swift
@ObservedObject var viewModel: WalletViewModel
```

意思：

```text
這個 View 只是觀察外面傳進來的 ViewModel，不負責建立它。
```

簡單判斷：

- View 自己建立 ViewModel：用 `@StateObject`
- 父層傳 ViewModel 進來：用 `@ObservedObject`

用錯會造成 ViewModel 被重建，或狀態莫名消失。

---

## 33. `Binding`：把子畫面的修改連回父畫面

例如：

```swift
@Binding var isPresented: Bool
```

子畫面可以：

```swift
isPresented = false
```

父畫面就會知道要關閉。

`Binding` 的意思是：

```text
這個值不是我擁有的，但我可以透過連結修改它。
```

常見用途：

- sheet 是否顯示
- toggle 開關
- text field 文字
- filter 選項

---

## 34. `@escaping`：closure 會被保存到函式結束後才呼叫

例如：

```swift
func present(content: @escaping () -> some View) {
    self.content = content
}
```

`@escaping` 的意思是：

```text
這個 closure 不會只在函式裡立刻用完，它可能被存起來，之後才呼叫。
```

Coordinator / Router / async callback 很常需要 `@escaping`。

---

## 35. `AnyObject`：protocol 只給 class 用

例如：

```swift
protocol WalletServiceDelegate: AnyObject {
    func didUpdate(state: WalletState)
}
```

為什麼要加 `AnyObject`？

因為只有 class 才能 `weak`。

```swift
weak var delegate: WalletServiceDelegate?
```

如果 protocol 沒有限制 class-only，Swift 不知道它能不能被 weak reference。

所以 delegate protocol 常常會寫 `: AnyObject`。

---

## 36. `actor` / concurrency 邊界：之後可以再深入

如果你之後看更深的 production code，可能會看到：

```swift
actor WalletCache {
    private var values: [String: WalletState] = [:]
}
```

`actor` 是 Swift concurrency 用來保護共享狀態的工具。

白話：

```text
同一時間只允許一條任務安全地碰這份資料。
```

你的專案目前比較多是 service / MainActor / async-await 邊界。

等你把現在這套看懂後，再學 actor 會比較順。

---

## 37. 讀大型 Swift 專案時，你可以這樣看語法

不要看到語法就只問：

```text
這行 Swift 是什麼意思？
```

更好的問法是：

```text
這個語法幫系統保護了什麼？
```

例如：

- `private(set)` 保護狀態不被外面亂改。
- `guard oldValue != state else { return }` 保護 UI 不被重複刷新。
- `weak delegate` 保護物件不互相 retain。
- `enum` 保護狀態不要互相矛盾。
- `struct + Equatable` 讓 state 可以被比較。
- `@MainActor` 保護 UI 更新在主執行緒。
- `Factory` 保護 View 不吃 domain raw data。
- `Identifiable` 保護 SwiftUI list diff 正確。

這就是你現在真正該練的眼睛。

---

## 38. 建議你的學習順序

1. 先看 `state + Equatable + didSet`。
2. 再看 `delegate + weak + AnyObject`。
3. 再看 `ViewModel @Published private(set)`。
4. 再看 `Factory` 怎麼把 domain model 轉成 view item。
5. 再看 `enum` 怎麼表達 sync / transaction / send 狀態。
6. 再看 async-await 怎麼從 View 進入 service。
7. 最後再看 coordinator / routing / module factory。

如果你把這幾個語法技巧看懂，你再回頭看 Unstoppable 那種大型專案，會突然覺得很多地方不再是魔法。

它們不是神秘寫法。

它們只是很多小小的 Swift 語法，被工程師拿來保護狀態、保護邊界、保護資料流。

---

## 39. `Summary struct`：把很多 service 的答案整理成一包

你現在專案裡有一個很重要的新例子：

```swift
struct MoneroPolicySummary: Equatable {
    let nodeName: String
    let isTrustedNode: Bool
    let nodeTrustText: String
    let restoreMode: MoneroRestoreSettings.Mode
    let restoreModeText: String
    let restoreHeightText: String
    let restoreDateText: String?
}
```

這種寫法在大型專案裡很常見。

白話說：

```text
不要讓每個畫面自己去問 node manager、restore settings、formatter。
先整理成一個乾淨的 summary，再丟給畫面或 factory 使用。
```

以前如果 send review 要顯示 Monero node，它可能會自己寫：

```swift
moneroNodeManager.currentNode.name
```

transaction info 也自己寫一次：

```swift
moneroNodeManager.currentNode.name
```

這樣短期可以動，但大型專案會慢慢壞掉。

因為同一個 domain 規則被複製到很多地方：

- send review 一套
- send submitted 一套
- tx info 一套
- settings 一套

只要其中一頁忘記改，使用者就會看到不一致的資訊。

所以現在改成：

```swift
let policy = semanticsService.moneroPolicySummary(for: wallet)
```

然後畫面只拿：

```swift
policy.nodeName
policy.nodeTrustText
policy.restoreModeText
policy.restoreHeightText
policy.restoreDateText
```

這就是「domain summary」的技巧。

它不是炫技。

它是在保護一件事：

```text
同一個鏈內策略，只能有一個來源。
```

---

## 40. 為什麼 `Summary` 常常會搭配 `Equatable`

你會看到：

```swift
struct MoneroPolicySummary: Equatable
```

這是為了讓系統未來可以做這種判斷：

```swift
guard oldSummary != newSummary else { return }
```

意思是：

```text
如果 node、restore mode、restore height 都沒有變，就不用重新刷新 UI。
```

這跟你前面看到的：

```swift
guard oldValue != state else { return }
```

是同一種思想。

大型 wallet 很多資料會一直更新：

- 價格
- 餘額
- sync progress
- transaction status
- node 狀態
- fee estimate

如果沒有 `Equatable` 這種比較能力，畫面很容易一直被不必要地刷新。

所以你要記住一個讀 code 的口訣：

```text
看到 Equatable，不要只想「可以比較」。
要想「系統準備用比較來避免無意義更新」。
```

---

## 41. `enum RawRepresentable + Equatable`：設定值適合這樣存

你現在的 Monero restore mode 是：

```swift
enum Mode: String, Equatable {
    case automatic
    case manual
    case full
}
```

這裡有兩個技巧。

第一個是 `String`：

```swift
enum Mode: String
```

代表每一個 case 都可以被存成字串。

例如：

```text
automatic
manual
full
```

這很適合放進 `UserDefaults`。

第二個是 `Equatable`：

```swift
enum Mode: String, Equatable
```

代表它可以被比較。

所以 `MoneroPolicySummary` 裡面有這個欄位：

```swift
let restoreMode: MoneroRestoreSettings.Mode
```

整個 summary 還是可以自動比較。

這就是 Swift 很漂亮的地方：

```text
小型 enum 表達 domain 狀態。
RawValue 負責儲存。
Equatable 負責狀態比較。
```

---

## 42. 讀到 service 時，先問它是「查資料」還是「整理語意」

例如：

```swift
final class MoneroNodeManager
```

它比較像「查資料 / 存資料」：

```text
目前選到哪個 node？
有哪些 node？
下一個 node 是誰？
```

但：

```swift
final class MoneroPolicySummaryService
```

它比較像「整理語意」：

```text
目前 node 顯示名稱是什麼？
trusted 要顯示成什麼文字？
restore mode 要顯示成什麼文字？
restore height 要顯示成什麼文字？
```

這兩種 service 不一樣。

你看大型專案時，如果每個 service 都只看成「工具類」，會很快迷路。

比較好的看法是：

```text
Manager / Storage：靠近資料來源。
Policy / Summary / Semantics：靠近 domain 解釋。
Factory：靠近畫面格式。
ViewModel：靠近畫面狀態。
View：只負責顯示。
```

這樣你就會比較看得懂為什麼檔案越拆越多。

不是為了複雜。

是為了讓每一層只回答一種問題。
