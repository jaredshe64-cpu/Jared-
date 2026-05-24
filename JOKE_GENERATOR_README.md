# 🎭 隨機笑話生成器

使用免費的 **JokeAPI** 生成隨機笑話的應用程式。支持 AutoHotkey 和 C# 兩個版本。

## 📌 API 信息

- **API 名稱**: JokeAPI v2
- **官方網站**: https://jokeapi.dev
- **免費使用**: ✅ 無需 API Key
- **速率限制**: 120 requests/minute

## 🚀 AutoHotkey 版本

### 文件位置
`AutoHotkey/joke_generator.ahk`

### 功能
- ✅ 獲取隨機笑話
- ✅ 複製笑話到剪貼板
- ✅ 清除文本框
- ✅ 簡單的 GUI 界面

### 使用方法
```ahk
1. 安裝 AutoHotkey v1.1
2. 運行 joke_generator.ahk
3. 點擊「獲取隨機笑話」按鈕
4. 點擊「複製笑話」複製到剪貼板
```

### 依賴
- AutoHotkey v1.1+
- Windows 系統
- 網絡連接

### 核心代碼
```autohotkey
; 使用 WinHttpRequest 獲取 API 數據
httpObj := ComObjCreate("WinHttp.WinHttpRequest.5.1")
httpObj.Open("GET", "https://v2.jokeapi.dev/joke/Any", false)
httpObj.Send()

if (httpObj.Status = 200)
{
    response := httpObj.ResponseText
    ; 解析 JSON 並提取笑話
}
```

---

## 🎯 C# 版本

### 文件位置
- `CSharp/JokeGenerator.cs` - 主類
- `CSharp/JokeGeneratorDemo.cs` - 演示程式

### 功能
- ✅ 獲取隨機笑話
- ✅ 按類別獲取笑話 (8 種類別)
- ✅ 複製到剪貼板
- ✅ 異步 HTTP 請求
- ✅ 交互式菜單

### 支持的類別
1. **Programming** - 程式設計笑話
2. **Misc** - 雜項笑話
3. **Knock-Knock** - 敲門笑話
4. **General** - 通用笑話
5. **Dark** - 黑色幽默
6. **Pun** - 雙關語
7. **Spooky** - 恐怖笑話
8. **Christmas** - 聖誕笑話

### 使用方法
```bash
# 方法 1: 直接運行演示程式
dotnet run --project CSharp/JokeGeneratorDemo.cs

# 方法 2: 在代碼中使用
var generator = new JokeGenerator();
var joke = await generator.GetRandomJokeAsync();
Console.WriteLine(joke);
```

### 核心代碼示例
```csharp
public async Task<Joke> GetRandomJokeAsync()
{
    HttpResponseMessage response = await _httpClient.GetAsync(_apiUrl);
    string jsonContent = await response.Content.ReadAsStringAsync();
    JObject jObject = JObject.Parse(jsonContent);
    
    if (jObject["type"]?.ToString() == "single")
    {
        return new Joke { Content = jObject["joke"]?.ToString() };
    }
    // ...
}
```

### 依賴
- .NET 5.0+
- Newtonsoft.Json (NuGet 包)
- 網絡連接

### NuGet 包安裝
```bash
dotnet add package Newtonsoft.Json
```

---

## 📊 笑話類型

API 返回兩種笑話類型：

### 1. 單行笑話 (Single)
```json
{
  "type": "single",
  "joke": "Why do Java developers wear glasses? Because they don't C#"
}
```

### 2. 兩部分笑話 (Two-part)
```json
{
  "type": "twopart",
  "setup": "Why do programmers prefer dark mode?",
  "delivery": "Because light attracts bugs!"
}
```

---

## 🔧 自定義修改

### 更改 API URL
```csharp
// 添加查詢參數
string url = "https://v2.jokeapi.dev/joke/Programming?type=single";

// 排除某些笑話類型
string url = "https://v2.jokeapi.dev/joke/Any?blacklistFlags=nsfw,religious";
```

### 添加錯誤處理
```csharp
try
{
    var joke = await generator.GetRandomJokeAsync();
    Console.WriteLine(joke);
}
catch (HttpRequestException ex)
{
    Console.WriteLine($"網絡錯誤: {ex.Message}");
}
```

---

## 🐛 故障排除

| 問題 | 解決方案 |
|------|--------|
| 獲取不到笑話 | 檢查網絡連接，確保 API 可訪問 |
| HTTP 錯誤 | 查看 API 狀態碼，檢查請求格式 |
| JSON 解析失敗 | 驗證 API 響應格式是否正確 |
| 複製失敗 | 檢查系統權限和 Windows 環境變量 |

---

## 📚 API 文檔
詳細信息請訪問: https://jokeapi.dev/

## 💡 擴展建議
- 添加笑話歷史記錄
- 支持多語言
- 添加笑話收藏功能
- 創建 Web 界面
- 實時更新笑話數據庫

---

**更新日期**: 2026-05-24
**版本**: 1.0
