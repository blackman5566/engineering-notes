# CustomAlertController / AlertFactory 設計說明  
集中管理所有彈窗邏輯，避免頁面持續發散、難以維護

## 🎯 這個模組在解決什麼問題？

在大型 App（尤其是舊專案）裡常見以下情況：

- 每個頁面自己寫自己的 Alert  
- Message / 選項 / 地圖 / RateUs / Photo… 10 種彈窗 10 種寫法  
- 每個頁面都複製相同的 present / animation / dismiss 邏輯  
- 遮罩顏色不一致、動畫不一致、行為不一致  
- 增加一個新彈窗就要同時修改多個頁面  

結果就是：

**彈窗發散、體驗不一致、難維護、難除錯、難追蹤。**

因此我把彈窗的邏輯從頁面抽離，收斂成單一模組：  
**一個入口（Factory） + 一套呈現邏輯（CustomAlertController）**。

---

## 💡 為什麼要這樣做？

我知道：

- iOS 原生有 UIAlertController  
- SwiftUI 有 alert() / sheet()  
- 也有許多第三方套件能做彈窗 UI  

但真正的問題不是「能不能做出彈窗」——  
而是：

> **專案長期維護時，彈窗分散在各頁面會成為巨大的技術債。**

因此我做的不是「造輪子」，  
而是 **把已經發散的彈窗集中管理，建立一致、可控、可維護的系統。**

這個設計讓：

- UI、動畫、遮罩統一  
- 新需求可以在一處擴充  
- 不會越做越混亂  
- 也方便追蹤行為（log / analytics）

---

## 🧱 架構概念（Architecture）

    ViewController（UI）
        ↓
    AlertFactory（建立彈窗）
        ↓
    CustomAlertController（通用呈現邏輯：轉場、遮罩、生命週期）
        ↓
    AlertViewController（個別彈窗內容）

---

## 🔎 元件職責

### 1. AlertType（enum）

- 統一管理所有彈窗種類  
- 例如：`.MessageAlert`、`.SelectOptionAlert`、`.GiftCardAlert`  
- 新增一個 alert 類型 → 只需多一個 enum case

### 2. CustomAlertControllerFactory

負責：

- 建立對應的 alert ViewController  
- 注入資料（parameter）  
- 注入 dismiss / submit block  
- 管理呈現入口  

所有彈窗都要經過 Factory → **Single Entry Point**。

### 3. CustomAlertController

負責：

- FadeIn / FadeOut 動畫  
- 遮罩層（半透明背景）  
- Safe Area、旋轉、生命週期  
- 點擊背景是否關閉  
- 狀態管理  

這讓所有 alert 的呈現邏輯統一又一致。

### 4. UIViewController Extension

提供全站一致的 API：

- `presentFormAlertController(...)`  
- `dismissAlertController(...)`  

頁面永遠不需要自己寫彈窗動畫。

---

## 🛠 使用方式（Example）

頁面只需提供資料 + 呼叫 Factory，不負責邏輯。

    func createGiftCardInfo() -> MessageInfo {
        let info = MessageInfo()
        info.titleText = "成功建立禮物卡"
        info.content = "太好了！快去看看你的卡片！"
        info.imageType = .MessageImageTypeSmile
        info.buttonType = .ButtonTypeSingle
        info.singleButtonTitle = "好"
        return info
    }

    func showSucceedCreatedDialog() {
        let param: NSDictionary = ["MessageInfo": createGiftCardInfo()]

        let vc = CustomAlertControllerFactory.presentFormSheetType(
            alertType: .MessageAlert,
            parameter: param,
            dismissBlock: nil,
            submitBlock: { _ in
                self.dismissAlertController(dismissStyleType: .Dismiss) {
                    self.submitBlock?(nil)
                }
            }
        )

        self.presentFormAlertController(
            customAlertController: vc!,
            presentStyleType: .FadeIn,
            completion: nil
        )
    }

---

## 🧩 新增一種彈窗要做什麼？

只需要三步：

### 1. 定義資料

決定彈窗需要哪些輸入參數（標題、內容、按鈕、icon…）。

### 2. Factory 增加一個 case

把 `.yourNewAlertType` 對應到新的 ViewController。

### 3. 實作新彈窗的 UI

只負責 UI 與資料綁定，不需要處理動畫、遮罩、生命週期。

---

## 🚀 模組帶來的好處

### ✔ 一致性（Consistency）

整個 App 的彈窗風格、動畫、遮罩、按鈕都一致。

### ✔ 高維護性（Maintainability）

新增一個 alert → 不用動任何頁面。

### ✔ 低耦合（Low Coupling）

頁面不需要知道彈窗背後的動畫／邏輯。

### ✔ 高可觀測性（Observability）

因為所有彈窗都經過 Factory →  
可以在 Factory 集中做：

- Log  
- Analytics  
- A/B testing  

### ✔ 易於測試（Testability）

邏輯集中 → 不需要在頁面 mock 整堆東西。

---

## 🏁 結語

這個模組不是單純做「美美的彈窗」——

它的核心目標是：

> **把整個 App 的彈窗邏輯統一、集中、系統化，  
> 避免專案隨著需求增加越來越失控。**

這就是架構工程師的價值：  
**讓專案越做越乾淨、越做越容易維護，而不是越做越混亂。**
