# UfiStorage 設計說明

## 1. 這個模組在解決什麼問題？

在實務專案裡，如果每個人都直接用 `UserDefaults` 或各種 plist 檔來存資料，通常會出現幾個問題：

- 每個地方自己定一組 `String` key，久了就變成「字串地獄」
- key 分散在各個檔案，很難全局搜尋／調整
- 型別不安全，改需求或 refactor 的時候很容易出錯
- 想從 UserDefaults 換成其它儲存方式（例如 DB、加密檔案）幾乎等於重寫全部呼叫點  

**UfiStorage 的目標**就是把「設定／輕量資料的儲存」變成：

1. **型別安全**：用 `StorageKey<Value>` 綁定 key 與型別  
2. **入口統一**：專案都走 `UfiStorage[.someKey]` 這個 API  
3. **可以替換實作**：未來要改成別種儲存方式，只要改一個地方，不用改呼叫點  


---

## 2. 核心概念：StorageKey + UfiStorage

### 2.1 StorageKey：宣告型別安全的 Key

所有 key 都透過 `StorageKey<ValueType>` 宣告，集中在 `StorageKeys` 的 extension 裡管理：

```swift
public class StorageKeys {
    fileprivate init() {}
}

public class StorageKey<ValueType>: StorageKeys {
    public let valueKey: String
    public init(_ key: String) {
        self.valueKey = key
        super.init()
    }
}
```

使用時會這樣宣告：

```swift
extension StorageKeys {
    static let fcmToken     = StorageKey<String>("fcmToken")
    static let hasOnboarded = StorageKey<Bool>("hasOnboarded")
    static let launchCount  = StorageKey<Int>("launchCount")
    static let tags         = StorageKey<[String]>("tags")
    static let meta         = StorageKey<NSMutableDictionary>("meta")
}
```

這樣做的好處：

- 每個 key 都有固定的型別（`String / Bool / Int / Array`…）
- 編譯期就可以抓到型別錯誤（例如你不小心把 Int 存成 String）
- 所有 key 集中管理，不會散落在專案各處  


---

### 2.2 UfiStorage：專案唯一的入口

`UfiStorage` 是 `CustomStorage` 的單例實例：

```swift
let UfiStorage = CustomStorage.instanceShare

class CustomStorage: NSObject {
    static let instanceShare: CustomStorage = {
        let instanceShare = CustomStorage()
        return instanceShare
    }()
}
```

所有存取都透過下標：

```swift
// 讀
let token: String = UfiStorage[.fcmToken]

// 寫
UfiStorage[.fcmToken] = "abc123"

// 刪除
UfiStorage.lwpDelete(.fcmToken)
```

不用再在專案各處直接碰 `UserDefaults` 或手動組檔名／路徑，未來要改儲存策略，只要改 `CustomStorage` 的實作即可。  


---

## 3. 底層實作與設計考量

### 3.1 資料存哪裡？

這套設計主要分兩種儲存來源：

1. **Document 資料夾的 plist**（可寫入）  
2. **Bundle Resource 裡的預設 plist**（唯讀，當作初始配置）  

`CustomStorage` 透過以下方法讀寫：

```swift
func documentFolderPathWithFilename(filename: String) -> String
func resourceFolderPathWithFilename(filename: String) -> String
func arrayInDocument(key: AnyObject) -> NSMutableArray?
func arrayInResource(key: AnyObject) -> NSMutableArray?
func dictionaryInDocument(key: AnyObject) -> NSMutableDictionary?
func dictionaryInResource(key: AnyObject) -> NSMutableDictionary?
```

流程大致是：

1. 先從 **記憶體 Cache** 找  
2. 找不到就從 Document 讀 plist  
3. Document 沒有就去 Bundle 裡找預設 plist  
4. 都沒有就建立一個空的集合（`NSMutableArray` 或 `NSMutableDictionary`）  


---

### 3.2 NSCache + runtime 關聯：避免頻繁 IO

為了避免每次修改 Array/Dictionary 就寫檔，UfiStorage 用了：

- `NSCache<AnyObject, AnyObject>` 保存「指標映射」
- `objc_setAssociatedObject` 把真正的物件掛在 cache 上
- 當 `NSCache` 要釋放物件時（`willEvictObject`），統一把關聯的物件寫回檔案

關鍵邏輯在這裡（概念化）：

```swift
extension CustomStorage: NSCacheDelegate {
    func cache(_ cache: NSCache<AnyObject, AnyObject>, willEvictObject obj: Any) {
        // 透過 pointerMapping 找出實際的物件與對應檔名
        // 判斷是 NSArray 或 NSDictionary
        // 寫回 Document 的 plist 檔
    }
}
```

`setObjectToCache` / `objectFromCache` 則負責把物件放進／取出 cache。  

這個設計的想法是：

- **Array／Dictionary** 多為可變集合，可能頻繁改動  
- 若每次改就寫檔，IO 負擔很大  
- 改成由 cache 統一管理「何時寫回磁碟」  


---

### 3.3 commonValue：統一儲存簡單型別

對於 `String / Int / Double / Bool` 等簡單型別，不直接用多個 plist 檔，而是集中存在一個叫 `commonValue` 的 dictionary 裡：

```swift
public subscript(key: StorageKey<String>) -> String {
    get {
        let commonDictionary = lwpDictionary(key:"commonValue")
        return commonDictionary.object(forKey: key.valueKey) as? String ?? ""
    }
    set {
        let commonDictionary = lwpDictionary(key:"commonValue")
        commonDictionary.setObject(newValue, forKey: key.valueKey as NSCopying)
    }
}
```

`Int / Double / Bool` 也是類似，只是用 `NSNumber` 包起來。好處是：

- 簡單型別都集中在 `commonValue.plist`
- 結構簡單、好 debug
- 也能享受前面 NSCache 的寫檔機制  


---

### 3.4 公用操作：刪除、檢查存在、強制寫檔

`CustomStorage` 另外提供一些公用方法：

```swift
// 刪除某個 key（UserDefaults or commonValue 裡）
public func lwpDelete<T>(_ key: StorageKey<T>)

// 判斷 key 是否存在
public func isHasKey<T>(_ key: StorageKey<T>) -> Bool

// 強制把 Cache 寫回磁碟
func lwpForceWrite()
```

其中 `lwpForceWrite()` 基本上是把 cache 清掉並呼叫 `UserDefaults.standard.synchronize()`，適合在「必須立即確保資料落盤」的情境使用（例如 app 將被殺掉前）。平常一般讀寫可以不用每次呼叫。  


---

## 4. 支援自訂型別（Object）的做法

除了原生型別與集合之外，UfiStorage 也支援儲存自訂物件，透過 `NSKeyedArchiver` / `NSKeyedUnarchiver` 搭配 `UserDefaults`。

### 4.1 UserDefaults + StorageKey 的封裝

```swift
extension UserDefaults {
    // Non-Optional
    func archive<T>(_ key: StorageKey<T>, _ value: T) {
        set(key, NSKeyedArchiver.archivedData(withRootObject: value))
    }

    // Optional
    func archive<T>(_ key: StorageKey<T?>, _ value: T?) {
        if let value = value {
            set(key, NSKeyedArchiver.archivedData(withRootObject: value))
        }
    }

    func set<T>(_ key: StorageKey<T>, _ value: Any?) {
        self.set(value, forKey: key.valueKey)
    }

    // Non-Optional
    func unarchive<T>(_ key: StorageKey<T>) -> T? {
        return data(forKey: key.valueKey).flatMap {
            NSKeyedUnarchiver.unarchiveObject(with: $0)
        } as? T
    }

    // Optional
    func unarchive<T>(_ key: StorageKey<T?>) -> T? {
        return data(forKey: key.valueKey).flatMap {
            NSKeyedUnarchiver.unarchiveObject(with: $0)
        } as? T
    }
}
```

### 4.2 在 CustomStorage 上提供自訂型別下標

```swift
extension CustomStorage {
    // 任意物件（Optional）
    public subscript(key: StorageKey<Any?>) -> Any? {
        get { UserDefaults.standard.unarchive(key) }
        set { UserDefaults.standard.archive(key, newValue) }
    }

    public subscript(key: StorageKey<Member>) -> Member {
        get { UserDefaults.standard.unarchive(key)! }
        set { UserDefaults.standard.archive(key, newValue) }
    }

    public subscript(key: StorageKey<CircleButtonResponse>) -> CircleButtonResponse {
        get { UserDefaults.standard.unarchive(key)! }
        set { UserDefaults.standard.archive(key, newValue) }
    }

    public subscript(key: StorageKey<Auth>) -> Auth {
        get { UserDefaults.standard.unarchive(key)! }
        set { UserDefaults.standard.archive(key, newValue) }
    }

    public subscript(key: StorageKey<LogObject>) -> LogObject {
        get {
            if UserDefaults.standard.unarchive(key) == nil {
                return LogObject()
            } else {
                return UserDefaults.standard.unarchive(key)!
            }
        }
        set {
            UserDefaults.standard.archive(key, newValue)
        }
    }
}
```

設計重點：

- 透過 `StorageKey<YourType>` 直接將自訂 model 與 key 綁在一起  
- 實際儲存格式是 `Data`（使用 NSKeyedArchiver）  
- 呼叫端仍然是熟悉的語法：

```swift
extension StorageKeys {
    static let currentUser = StorageKey<Member>("currentUser")
}

// 讀寫
let user: Member = UfiStorage[.currentUser]
UfiStorage[.currentUser] = newUser
```


---

## 5. 使用範例整理

### 5.1 宣告所有 Key（建議集中管理）

```swift
extension StorageKeys {
    // 原生型別
    static let fcmToken     = StorageKey<String>("fcmToken")
    static let hasOnboarded = StorageKey<Bool>("hasOnboarded")
    static let launchCount  = StorageKey<Int>("launchCount")

    // 集合型別
    static let tags = StorageKey<[String]>("tags")
    static let meta = StorageKey<NSMutableDictionary>("meta")

    // 自訂物件
    static let currentUser = StorageKey<Member>("currentUser")
    static let logObject  = StorageKey<LogObject>("logObject")
}
```

### 5.2 實際存取

```swift
// Bool
UfiStorage[.hasOnboarded] = true

// Int（累加）
UfiStorage[.launchCount] = UfiStorage[.launchCount] + 1

// Array / Dictionary
UfiStorage[.tags].append("dark_mode")
UfiStorage[.meta].setObject("TW", forKey: "region" as NSCopying)

// 自訂物件
let user: Member = UfiStorage[.currentUser]
UfiStorage[.currentUser] = user

// 強制寫檔
UfiStorage.lwpForceWrite()

// 刪除
UfiStorage.lwpDelete(.fcmToken)
```


---

## 6. 注意事項與適用情境

1. **多執行緒／並發情境**  
   - `NSMutableArray` / `NSMutableDictionary` 是可變集合，多執行緒同時寫會有風險，建議在外層用 `DispatchQueue` 或 actor 做序列化。  

2. **寫入時機**  
   - 大多數情況可以依賴 NSCache 驅動的延遲寫檔  
   - 需要**立即**落盤（例如重要設定、登出前）再呼叫 `lwpForceWrite()`  

3. **與現代替代方案的關係**  
   - 這套設計是當年基於 UserDefaults + plist 的封裝  
   - 現在有更多選擇（例如 Combine / Swift Concurrency + 現代化持久層、`Codable` + JSON、Keychain、SQLite 等）  
   - 但這份實作想呈現的是：  
     - 如何把「雜亂的設定存取」抽象成一個**可替換的 Storage 層**  
     - 如何利用 `StorageKey<Value>` 做出**型別安全的 Key 管理**  
     - 如何用 `NSCache + runtime` 控制 IO 時機  

4. **適合使用的場景**  
   - 設定值／旗標（如 onboarding、feature 開關）  
   - 簡單的快取資料（tags、meta 資訊）  
   - 少量自訂物件設定（登入資訊、最近操作紀錄…）  


---

## 7. 小結：為什麼我會這樣做？

當時在維護舊專案時，遇到的最大痛點是：

- 各種設定到處寫 `UserDefaults.standard.set(_, forKey: "someKey")`
- key 分散、字串錯誤難以追查
- 想重構儲存結構時，牽一髮動全身  

所以我把需求抽象成一個 **「型別安全＋統一入口的 Storage 層」**：

1. 用 `StorageKey<Value>` 把 key 跟型別綁定起來  
2. 用 `UfiStorage[...]` 當全專案唯一入口  
3. 用 NSCache + plist 把**快取管理與寫檔時機**封裝起來  
4. 透過 extension 再加上「自訂物件支援」  

現在回頭看，雖然有很多更現代的方案，但這個設計展示的是：

- 我會把「到處零散的功能」收斂成「一個乾淨的系統抽象」  
- 從 **維護性**、**擴充性**、**實務落地** 的角度去設計，而不是只顧眼前一兩個功能  

這就是 UfiStorage 這個模組背後的設計理念。
