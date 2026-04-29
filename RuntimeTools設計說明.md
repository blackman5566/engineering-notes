# 🧩 BlockAction 系列設計說明  
（UIBarButtonItem / UIButton / UIGestureRecognizer / UISwitch）

這組 BlockAction 擴充的目的不是「造輪子」，  
而是為了解決我在維護大型 UIKit 專案時遇到的核心問題：

> target–action 分散在各頁面、樣板過多、可讀性差、重構困難。

因此我將 UI 元件的事件統一封裝成 **閉包（closure）**，  
讓按鈕點擊、手勢、開關等 UI 行為，  
可以在初始化時就寫在 UI 附近，讓程式碼更清晰、更容易重構。

---

# 🎯 要解決的痛點

## 1. 原生 target-action 過於冗長
傳統 UIKit 事件需要：

- 宣告 @objc func
- 建立 selector
- addTarget/removeTarget
- 維護 action 與 UI 位置不同步

久了造成：

- selector 四散在不同檔案
- 想找事件要跳好幾個位置
- 同樣事件寫 N 次

---

## 2. UI 與事件分離 → 可讀性差
界面：

    let button = UIButton()

事件卻在 40 行下方：

    @objc func submit() { ... }

在大型專案維護上非常痛苦。

---

## 3. 難以重構、難以搬移
UI 與事件斷開，導致：

- 想搬一個 UI → 還要找 selector
- 事件散落 → 很多 dead code 不易清理
- prototype / demo 編寫速度被拖慢

---

# 🧠 設計理念：用關聯物件（Associated Object）保存閉包

核心概念：

1. UI 元件（button / barButton / switch / gesture）加上一個 blockAction 屬性  
2. blockAction 透過 Associated Object 存取  
3. 當事件觸發時，統一呼叫 invokeBlockAction()

整個流程清楚、可預測、容易維護。

---

# 🛠 各元件的設計重點

---

## 1️⃣ UIBarButtonItem + BlockAction

### ✨ 解決什麼？
- 不再需要 selector
- NavigationBar 按鈕建立簡潔
- 右上 / 左上按鈕行為可以就近閱讀

### ✨ 設計方式
- target → 自己
- action → invokeBlockAction
- block 存在 Associated Object

### ✨ 使用方式
    let barButton = UIBarButtonItem(title: "OK", style: .plain) {
        print("pressed")
    }

---

## 2️⃣ UIButton + BlockAction

### ✨ 解決什麼？
- 行為可以直接寫在 UI 旁邊
- 多個 UIControl.Event 可一次處理
- 大幅減少 @objc 方法

### ✨ 使用方式
    button.addBlockAction(for: .touchUpInside) {
        print("button tapped")
    }

---

## 3️⃣ UIGestureRecognizer + BlockAction

### ✨ 解決什麼？
- 不需寫 handleTap()
- 手勢與行為貼在一起
- 適用 Tap / Pan / LongPress / Swipe 等全部手勢

### ✨ 使用方式
    let tap = UITapGestureRecognizer {
        print("view tapped")
    }
    view.addGestureRecognizer(tap)

---

## 4️⃣ UISwitch + BlockAction（含 sender）

### ✨ 解決什麼？
- 直接把 sender 帶進 block
- 適合大量動態產生 switch 的情境

### ✨ 使用方式
    mySwitch.addBlockAction { sender in
        print("switch state:", sender.isOn)
    }

---

# 🧱 這樣做的好處

## ✔ 1. UI 與邏輯更接近，閱讀性大幅提升
你看到 UI → 馬上知道它的行為。

不用再找 selector、翻頁面、跳檔案。

---

## ✔ 2. 程式碼更短、更乾淨、更一致
不需要再寫這些样板：

    @objc func tapped() {}
    button.addTarget(self, action: #selector(tapped), for: .touchUpInside)

改成：

    button.addBlockAction { ... }

---

## ✔ 3. 更容易重構、搬移、複製 UI
因為行為綁在 UI 旁邊：

- 搬 UI → 行為跟著搬  
- 刪 UI → 行為自然消失  
- prototype / demo 開發速度提升  

---

## ✔ 4. 適用「舊專案」的漸進式改善
你有提到：

> 我知道現在 iOS 有 UIAction / SwiftUI / Combine，  
> 但舊專案不能一次大改。

這組 BlockAction 的好處在於：

- 不用動既有架構
- 不會壞既有 target-action
- 可以逐步納入
- 大幅降低切換的風險

非常適合傳統 UIKit 專案向更現代工程風格過渡。

---

## ✔ 5. 提升工程品質（抽象化 + 收斂能力）
這個模組展示了：

- 你能發現共通問題  
- 能抽象出統一 API  
- 能減少樣板，提升維護性  
- 能設計可擴展的 UI 行為系統  

這些能力比「知道什麼新語法」更有價值。

---

# 🔍 2025 的反思：  
即使程式碼較早（2017），  
但架構思想仍然完全適用於今天：

- 行為收斂  
- API 統一  
- 低耦合  
- 善用 runtime  
- 提升可維護性

這些都是資深工程師該具備的思維。

---

# 🏁 結語

BlockAction 系列不是要取代原生 API，  
而是要讓：

> **事件處理更簡潔、可讀、可維護、可移植。**

這是一個「把發散行為收斂」的模組，  
是大型 UIKit 專案非常需要的工程品質改善手段。
