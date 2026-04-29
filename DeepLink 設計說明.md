# DeepLinkRouter / DeepLinkActionHandler  
將散落頁面的 DeepLink 行為收斂成可維護的行為模組

## 📌 為什麼需要這個模組？

當我接手舊專案時，DeepLink 相關邏輯普遍散落在各個頁面內：

- OrdersVC、HomeVC、ProfileVC… 都在處理自己的 DeepLink
- 一個頁面可能包含 5~10 種不同跳轉行為
- 新功能越加越多，`switch / if else` 越堆越長
- UI Controller 變成「路由中心 + UI 控制器」的混合體

結果就是：  
**難維護、難擴充、難測試。**

這個模組的目的，就是把 DeepLink 的「行為」抽出來集中管理。

---

## 🎯 設計原則

### ✔ 1. 行為集中管理（Single Source of Truth）
所有 DeepLink 行為都進到 `DeepLinkActionHandler` 處理，不再散落於 UI。

### ✔ 2. UI 不再依賴跳頁邏輯
ViewController **只負責 UI**，DeepLink 行為完全交由 Handler 執行。

### ✔ 3. 高內聚、低耦合
新增一個 DeepLink，不需要動到多個頁面：
- Enum 加新的 action  
- Handler 寫對應行為  
- UI 完全不用動  

### ✔ 4. 可測試（Testable）
因為 Handler 不依賴 UI，你可以：
- mock navigation  
- 驗證行為流程  
- 減少回歸錯誤

---

## 🧱 架構概覽

```
ViewController（UI）  
   ⬇  
DeepLinkActionHandler（行為、跳頁、商業邏輯）
```

- `DeepLinkAction`: Enum 定義所有支援的行為  
- `DeepLinkActionHandler`: 負責執行行為（導航 / 分支流程 / 邏輯處理）
- `Coordinator / Router`（可選）: 若 App 較大，可以將跳頁再往下拆成 Router 層

---

## 🔧 使用方式（範例）

```swift
let handler = DeepLinkActionHandler(navigation: nav)

handler.handle(.openOrder(id: "OID-123"))
handler.handle(.openProfile)
```

Handler 裡只需要：

```swift
func handle(_ action: DeepLinkAction) {
    switch action {
    case .openOrder(let id):
        navigateToOrder(id)
    case .openProfile:
        navigateToProfile()
    }
}
```

UI Controller 完全不需要知道跳頁細節。

---

## 🧩 為什麼不用現成的解法？

我知道：

- 大部分公司現在會用路由框架（RouteKit、RIBs、Coordinator Pattern）
- Branch、Firebase Dynamic Link 也能自動 mapping URL → 行為
- SwiftUI 有 `@Environment(\.openURL)`

但：

> **當我接手的專案有大量歷史包袱時，這些套件沒辦法直接把爛掉的結構救回來。**

因此我做了這個決策：

👉 **把 DeepLink 行為統一收斂並模組化**  
先讓專案重新可維護，再慢慢導入更現代化的架構（如果有需要）。

這也是工程師真正的價值——  
不是造輪子，而是能「讓壞掉的輪子重新能跑」。

---

## 🧭 模組帶來的好處

- 增加 DeepLink 時完全不會影響 UI
- 所有行為集中，可做完整 Log + Analytics
- 避免跳頁邏輯散落 10+ 個檔案
- 減少耦合、增加可讀性
- 可以輕鬆做單元與整合測試
- 對 PM 來說，需求溝通更容易（因為有真正的行為層）

---

## Summary

這個模組展示的不只是技術，而是：

### **🧠 我如何在大型舊專案中重建秩序、提升可維護性。**

這是我在 iOS 架構經驗中的一部分：  
不只是寫功能，而是讓系統更健康、可擴充、可長期維護。

