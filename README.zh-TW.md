<p align="center"><img src="assets/logo.svg" alt="WinRust" width="140"></p>

<h1 align="center">WinRust</h1>

<p align="center"><b>告別肥大，還你輕快的 Windows。</b><br>以 Rust 重新打造的工作列、檔案總管、檔案搜尋與工作管理員：原生、輕量、極速。</p>

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><img src="https://img.shields.io/github/v/release/Lemxy/WinRust?style=for-the-badge&logo=github&label=release&color=B7410E" alt="最新版本"></a>
  <a href="https://github.com/Lemxy/WinRust/releases"><img src="https://img.shields.io/github/downloads/Lemxy/WinRust/total?style=for-the-badge&label=downloads&color=0078D4" alt="下載次數"></a>
  <a href="https://github.com/Lemxy/WinRust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/Lemxy/WinRust/build.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build" alt="建置狀態"></a>
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square" alt="Windows 10 | 11 x64">
  <img src="https://img.shields.io/badge/made%20with-Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/no-.NET%20%C2%B7%20Electron-6E5494?style=flat-square" alt="無 .NET、無 Electron">
  <img src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-555?style=flat-square" alt="授權條款">
  <a href="https://github.com/Lemxy/WinRust/stargazers"><img src="https://img.shields.io/github/stars/Lemxy/WinRust?style=flat-square&logo=github&color=E3B341" alt="Stars"></a>
</p>

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><b>⬇ 下載 WinRust.exe</b></a> ·
  <a href="#安裝方式">安裝方式</a> ·
  <a href="#安裝內容">安裝內容</a> ·
  <a href="#社群">社群</a> ·
  <a href="https://discord.gg/5H4r7kBsxP">Discord</a>
</p>

<p align="center"><a href="README.md">English</a> | <a href="README.ru.md">Русский</a> | <a href="README.ja.md">日本語</a> | <a href="README.pt-BR.md">Português (Brasil)</a> | <a href="README.zh.md">简体中文</a> | 繁體中文 | <a href="README.ko.md">한국어</a> | <a href="README.fr.md">Français</a></p>

![WinRust 工作列與設定選單（紅寶石佈景主題）](docs/screenshots/taskbar.webp)

> [!WARNING]
> **請先閱讀：** WinRust 會停用 Windows 搜尋服務、隱藏原本的工作列，並可選擇停用作為系統外殼的 `explorer.exe`。執行檔尚未進行程式碼簽章，因此 SmartScreen 會跳出警告。安裝程式會先嘗試建立系統還原點（Windows 僅在開啟系統保護且 24 小時內最多建立一次時才會建立），建議先在備用電腦或虛擬機器上測試。
>
> **請僅從 [GitHub Releases](https://github.com/Lemxy/WinRust/releases) 下載。** WinRust 沒有官方網站：`winrust.com` 並非本專案所有。

## 為什麼選擇 WinRust

<table>
<tr>
<td width="33%" valign="top">⚡ <b>極速</b><br>開啟資料夾視窗只需 60 ms（原本為 420 ms），搜尋整個 C: 磁碟機只需 45 ms（詳見<a href="#效能測試">效能測試</a>）。</td>
<td width="33%" valign="top">🪶 <b>輕量</b><br>整套外殼僅佔用 46 MB 記憶體，原本的 `explorer.exe` 佔用 366 MB。</td>
<td width="33%" valign="top">🦀 <b>原生</b><br>精巧的 Win32 程式：不依賴 .NET、不使用 Electron。</td>
</tr>
<tr>
<td width="33%" valign="top">↩️ <b>可還原</b><br>變更前都會先備份原始數值，解除安裝時完整復原。按一個按鈕即可全部移除。</td>
<td width="33%" valign="top">🎨 <b>高度自訂</b><br>超過十種風格（包含 Liquid Glass 的 Oxid Dock 測試版）、任意色彩、工作列可停靠在螢幕任一邊緣，並支援 12 種語言。</td>
<td width="33%" valign="top">💬 <b>社群共建</b><br>歡迎到 <a href="https://discord.gg/5H4r7kBsxP">Discord</a> 以英文或俄文交流、求助或分享設定。</td>
</tr>
</table>

## 畫面預覽

| 執行視窗（Win+R） | 檔案管理員 |
|---|---|
| ![含近期命令的執行視窗](docs/screenshots/run.webp) | ![rust-explorer，紅寶石佈景主題](docs/screenshots/explorer.webp) |

**工作管理員**（俄文介面）

![工作管理員](docs/screenshots/task-manager.webp)

## 安裝方式

1. 從 [最新版本頁面](https://github.com/Lemxy/WinRust/releases/latest) 下載 `WinRust.exe`（支援 Windows 10/11，x64）。
2. 以系統管理員身分執行。
3. 選擇 **建議選項（Recommended）** 並按下 **安裝（Install）**：只會安裝磁碟分析、相片檢視器與設定，不會取代或移除任何 Windows 項目。若想安裝其他元件，請選擇 **自行選擇（Choose yourself）**。清單分為四個區段：**外殼（Shell）**（工作列與取代檔案總管）、**取代 Windows 程式**（搜尋、工作管理員、記事本、小算盤等）、**不變更 Windows 的程式** 與 **Windows 清理**。清單會以系統目前狀態為準：勾選想安裝的項目，取消勾選已安裝的元件即可解除安裝。元件會依正確順序安裝；單一項目失敗或被略過不會中斷其他項目，最後一頁會列出每個元件的結果。

**先試用看看：** 在尚未安裝任何元件時，首頁會提供 **「不安裝，先試用 15 分鐘」**：工作列、「開始」功能表與快速設定會從暫存資料夾執行，時間到後自動關閉並恢復原本的 Windows 工作列，不會安裝任何檔案。

Windows 搜尋為選用項目：在精簡版 Windows（例如未內建 Windows 搜尋服務的 LTSC 映像）中，該步驟會以警告略過，不會導致整個安裝失敗。

若 UAC 要求輸入**另一位系統管理員**的密碼，每位使用者的設定（開機啟動項目、排程工作、PowerShell 設定檔、搜尋權限）仍會套用至目前登入的使用者，而非您輸入的管理員帳戶。如果安裝程式無法判定目前登入的使用者，會在進行任何變更前停止。

**自動更新：** 首次安裝後，系統會建立名為 `WinRust-update` 的排程工作（以 `SYSTEM` 身分執行，不會跳出 UAC 提示），於開機時與每天檢查一次最新版本。它會下載新版 `WinRust.exe`（及該版本獨立提供的程式），並使用專案金鑰簽署的資訊清單驗證每個檔案（遭竄改或未簽署的版本會被拒絕）；接著由新版 `WinRust.exe` 取代內容有差異的已安裝程式。僅會取代已經安裝的檔案。執行中的程式會在下次啟動時（重新登入或重新啟動後）切換至新版本。記錄檔位置：`%ProgramData%\plugin-launcher\install.log`（以 `autoupdate:` 開頭的行）。若要關閉自動更新，請在「工作排程器」中停用 `WinRust-update`；執行 **移除 WinRust** 也會一併刪除它。

**手動更新：** 從 Releases 頁面下載新版 `WinRust.exe`，以系統管理員身分執行後按下首頁的 **更新…（Update…）**：所有已安裝的元件都會預先勾選，取消勾選想維持原狀的項目後按下 **更新（Update）** 即可。您的個人設定與已備份的 Windows 原始值都會保留。

安裝程式預設為英文介面，角落提供語言下拉選單：`English`、`Русский`、`日本語`、`Português (Brasil)`、`简体中文`、`Čeština`、`Español`、`Deutsch`、`Français`、`Türkçe`、`繁體中文`、`한국어`（尚未翻譯的文字會顯示英文）。工作列齒輪圖示（**工作列設定 → 語言**）與 `rust-settings` 的「個人化」頁面（**介面語言**）也提供相同清單。選擇會儲存於 `%ProgramData%\WinRust\lang.txt`（`en`、`ru`、`ja`、`pt`、`zh`、`cs`、`es`、`de`、`fr`、`tr`、`zh-TW`、`ko`）；所有執行中的 WinRust 程式會在一秒內即時切換，無須重新啟動（部分在開啟視窗時才建立的文字，例如選單或欄位標題，會在下次開啟視窗時套用新語言）。

## 防毒軟體警告

部分防毒軟體（如 Kaspersky、ESET 或 VirusTotal 上的少數引擎）可能會將 `WinRust.exe` 標記為可疑，或刪除其解壓縮出的程式。這些屬於啟發式判斷，並非已知惡意程式特徵碼。防毒軟體容易誤判的原因如下：

- 執行檔尚未進行程式碼簽章；
- 所有程式都打包在單一檔案中，安裝時才會解壓縮；
- 系統外殼取代工具的必要行為：透過排程工作在登入時啟動程式、監聽 `Win` 鍵快速鍵、停止 `explorer.exe` 與 Windows 搜尋服務。

若想驗證下載的檔案：

- `Get-FileHash WinRust.exe` 的雜湊值必須與同一版本 `manifest.txt` 中的雜湊值相符（該檔案已以專案金鑰簽署，自動更新工具也是驗證同一份檔案）；
- 所有原始碼皆公開於此儲存庫，CI 會在每次推送時進行建置與測試。

如果安裝程式提示某個檔案被移除，表示防毒軟體將它隔離了：請從隔離區還原，並協助向防毒廠商回報誤判（多數廠商都提供線上回報表單）。

## 移除方式

- 在安裝程式首頁按下 **移除 WinRust** 即可復原所有變更：Windows 搜尋、工作列、檔案總管與相關服務都會恢復。
- 若手邊沒有安裝程式（例如被防毒軟體刪除了）：前往 **設定 → 應用程式 → 已安裝的應用程式 → WinRust → 解除安裝**，效果與移除 WinRust 相同。
- 單獨移除某個插件：`plugin-launcher uninstall <plugin>`（詳見[命令列](#命令列)）。
- **如果畫面沒有工作列或桌面：** 請按 `Ctrl+Alt+Del` → 開啟 **工作管理員** → **執行新工作** → 輸入 `explorer.exe`，接著再開啟安裝程式並按下 **移除 WinRust**。

解除安裝 `rust-explorer` 時，系統會還原安裝前備份的服務啟動類型與 `svchost` 合併門檻值。啟動設定曾被變更的服務，也會恢復至變更前記錄的執行或停止狀態。較舊版本的安裝僅能還原當時有保存的數值。

## 安裝內容

| 插件 | 功能說明 | 對 Windows 的變更 |
|---|---|---|
| **rust-search** | 搜尋所有 `NTFS` 磁碟機上的檔案（`Alt+Space`）。搭配 `topbar` 時，按 `Win+R` 可開啟執行模式：支援歷史紀錄、資料夾自動補齊（`Tab`）、`Ctrl+Shift+Enter` 以系統管理員身分執行。`Win+S` 與 `Win+Q` 也能開啟搜尋。結果上方會顯示即時列：小算盤（輸入 `2+2*2`，按 `Enter` 複製結果）、以名稱搜尋 Windows 工具與設定、`kill <name>` 結束處理程序，以及您安裝的模組命令。「開始」功能表頂端會釘選**模組商店**（或直接輸入 `mods`）：提供以 WinRust 模組語言編寫的社群模組（快速鍵、搜尋命令、計時器、對視窗／電池／剪貼簿的反應、工作列小工具、文字展開；在沙箱中執行，安裝前會顯示權限），經審核並簽署的模組會標示 **✓ 經審核員審查**（[自行製作模組](mods/README.md)）。若想將特定資料夾排除在搜尋結果外，請在 `%APPDATA%\WinRust\search-exclude.txt` 中每行填入一項：`D:\Builds`（該資料夾及子內容）、`W:`（整個磁碟機）或 `node_modules`（任何位置的同名檔案或資料夾）；下次搜尋即會生效。若要停止為某個磁碟機建立索引，請在「工作排程器」中停用對應的 `rs-search-<磁碟機代號>` 排程工作（需系統管理員權限）：重新安裝與更新都會保留停用狀態。搜尋檔案內容請輸入 `text:關鍵字 *.rs C:\folder`（副檔名與資料夾皆可省略，預設為使用者設定檔目錄）：支援純文字、PDF 與 Office 文件，並優先搜尋近期修改的檔案。此功能沒有背景索引：首次搜尋會讀取檔案內容，可能需要數分鐘（防毒軟體會在開啟時逐一掃描），之後的搜尋只需數秒。索引資料會儲存於 `%LOCALAPPDATA%\rs-search\content.bin`（數十萬個檔案約佔用數百 MB）。 | 停用 `WSearch`（Windows 搜尋）服務、封鎖 `SearchHost.exe`、隱藏工作列搜尋方塊 |
| **rtaskmgr-win32** | 工作管理員（按 `Ctrl+Shift+Esc` 開啟）。 | 將 `taskmgr.exe` 重新導向至此程式（不會修改系統檔案本身）。一併安裝 `rs-du` 磁碟清理工具。**速度**頁面提供選用且可還原的開關：遊戲／工作設定檔（停止背景服務、關閉啟動器或同步軟體，結束後可重新啟動；開啟遊戲模式時，會將持續佔用 CPU 核心的背景程式設為效率模式）、清除待命記憶體快取（立即清除，或在 `topbar` 執行期間自動清除）、封鎖 Windows 開始功能表／小工具／Phone Link 處理程序、以每週一次的 `winget upgrade` 取代第三方更新程式、為建置快取與遊戲庫加入 Defender 排除項目、加速 `NTFS`（停用最後存取時間更新與 8.3 短檔名）、封鎖廣告的 `hosts` 檔、減少背景作業（限制 `Microsoft Store` 應用程式在背景執行、停用點對點更新分享、取消開機啟動延遲），以及關閉虛擬化型安全性／記憶體完整性（提升遊戲效能但會降低核心防護，執行前會先詢問）。**啟動**頁面也會列出登入／開機排程工作與第三方自動啟動服務，並顯示它們對最近開機時間的影響（來自 Windows 自身的開機記錄）。**效能瓶頸**會顯示驅動程式時間（DPC／中斷）、無回應的視窗、磁碟過慢與開機耗時。解除安裝時會全部復原。 |
| **topbar** | Windows 11 風格工作列：視窗切換、時鐘、音量、選單。無須 `explorer.exe` 也能顯示彈出式通知；可隱藏搜尋、工作檢視與齒輪按鈕；支援寬版搜尋方塊、文字大小調整與觸控式鍵盤按鈕。新增選項：應用程式列置中、每條工作列僅顯示該螢幕的視窗、多個視窗按一下顯示預覽、`PrtSc` 區域螢幕擷取、關閉 `Alt+Tab` 懸停效果或商店橫幅。點選通知可檢視完整內容，網路清單內建 VPN 按鈕。 | 隱藏原本的 Windows 工作列。一併安裝 `reshell`（快速鍵：`Win+Ctrl+1/2/3` 與 `Win+\`` 切換虛擬桌面、`Win+1..9` 開啟工作列上的應用程式按鈕、`Win+D` 顯示桌面、`Win+I` 開啟設定、`Win+E` 開啟檔案管理員；若工作列當掉會自動恢復原本工作列）、`rs-du`，並在 PowerShell 設定檔加入一段設定（`zoxide`、`grep`=rg、`ll`=eza、`cat`=bat；未安裝這些工具時不會產生作用）。點擊齒輪圖示（或在工作列按右鍵選 **工作列設定**）會開啟設定視窗，左側包含：佈景主題與色彩（風格、工作列與 WinRust 視窗任意色彩、工作列不透明度）、已儲存的外觀（儲存並切換自訂外觀）、位置與大小（底／頂／左／右邊緣、自動隱藏、工作列／圖示／文字大小）、工作列按鈕（置中或像 Windows 10 靠左、「開始」置於最左角、顯示哪些按鈕）、視窗與通知（貼齊、並排、每個螢幕都顯示工作列、`Alt+Tab`）、語言與重設；變更會立即套用，也支援鍵盤操作（方向鍵、`Enter`、`Tab`、`Esc`）。可透過拖曳重新排列應用程式按鈕。另外：「開始」功能表會依資料夾群組應用程式（釘選項目維持在頂端，其餘列於下方）；開啟寬版搜尋方塊時可直接輸入，結果會在上方展開；內建 CPU 與記憶體小工具；外接螢幕的工作列可顯示各自的系統匣圖示；拖曳視窗時按滑鼠中鍵可將視窗移至下一個螢幕。 |
| **rust-explorer** | 支援分頁的檔案管理員，左側窗格包含桌面資源回收筒、WSL 與 OneDrive；支援「在終端機／VS Code 中開啟」；可選用單一視窗開啟所有資料夾；支援與手機互傳檔案。 | 資料夾與磁碟機會改由此程式開啟；**停止將 `explorer.exe` 作為系統外殼**（若 `topbar` 失敗會自動恢復）。首次安裝且可備份原始值時，會調整 `InventorySvc` 與 `DoSvc` 的啟動設定以及 `svchost` 合併門檻值。內建高速複製引擎（在 SSD 上同時複製多檔、大型檔案採無快取寫入、狀態列顯示進度）與右鍵 **壓縮為 ZIP**（多核心平行壓縮）／ **解壓縮至此**（支援 ZIP 與 7z）；`.zip` 可直接像資料夾般開啟瀏覽、複製取出或直接開啟檔案。其他程式呼叫「在資料夾中顯示」時會自動選取目標檔案（支援下載、文件、桌面、圖片、音樂、影片與釘選資料夾，即使當下沒有視窗開啟亦然）；支援滑鼠上一頁／下一頁側鍵；在桌面按右鍵可隱藏或調整圖示與文字大小、開啟顯示設定與個人化；桌面與資料夾選單也支援以系統管理員身分在此資料夾開啟 `cmd` 或 PowerShell；手機與相機將顯示於「可攜式裝置」（可瀏覽並開啟檔案）。需要搭配 `topbar`。 |
| **rust-explorer-app** | 僅安裝 `rust-explorer` 檔案管理員，與傳統 Windows 工作列並行使用（「開始」功能表中顯示 `WinRust Explorer`）；不需要 `topbar`。位於 **自行選擇** 的「不變更 Windows 的程式」區段。 | 除了放入檔案與建立捷徑外，不變更任何系統設定 |
| **wiztree** | 磁碟空間分析圖（「開始」功能表中顯示 `WinRust Disk`）。 | 除了放入檔案與建立捷徑外，不變更任何系統設定 |
| **photoview** | 快速相片檢視器。 | 加入「開啟方式」選單（不會設為預設程式） |
| **wintools** | 自建記事本、小算盤、登錄編輯程式、事件檢視器、裝置管理員、磁碟管理、媒體播放器與彈出式通知。磁碟管理僅對非系統磁碟區提供格式化、調整大小、建立與刪除；通知中心僅顯示自身通知。 | 套用目前的 WinRust 風格。透過 IFEO 取代記事本、小算盤、`regedit`、事件檢視器、裝置管理員、磁碟管理與 Windows Media Player；解除安裝即恢復原本程式 |
| **rust-settings** | 用 Rust 打造的設定：顯示器（解析度、更新頻率）、音效（音量）、電源計畫與磁碟空間、各應用程式獨立音量與輸出裝置、夜間光線、拖曳排列多螢幕、網路介面卡、每張介面卡的 Wi-Fi（密碼或 802.1X）、VPN 與 Proxy、行動熱點（名稱、密碼）、藍牙、應用程式、Windows Update、磁碟清理、佈景主題與關於。**右鍵選單**頁面可停用其他程式加入右鍵選單的項目（可還原，重新啟動檔案管理員後生效）。支援藍牙檔案傳輸、各介面卡收發流量統計，以及顯示程式大小與安裝日期。**安全性**頁面會顯示防毒與防火牆狀態、執行快速／完整／資料夾掃描、更新病毒定義、列出近期偵測項目以及 SmartScreen、記憶體完整性、安全開機與 TPM 狀態；關閉防護會開啟 Windows 原生視窗。**動態桌布：**個人化頁面會列出您訂閱的 Wallpaper Engine 影片，並可於桌面圖示後方播放（可依螢幕個別設定音量、播放速度、填滿或符合、遊戲與全螢幕時暫停；不支援場景與網頁型桌布），也可加入自己的影片（**新增影片…**）。 | 除了放入檔案與建立捷徑外，不變更任何系統設定。按下 `Win+I` 與工作列選單會開啟此視窗而非 Windows 設定（僅少數頁面會開啟系統原生設定） |
| **debloat** | 停用遙測、診斷、Copilot、Recall、開始功能表廣告與 Edge 背景執行。 | 修改服務與登錄檔原則；舊設定值皆會保存，解除安裝時還原。**僅限命令列：** `install debloat --yes` |
| **purge** | 如同 Tiny11 般移除預先安裝的多餘程式：Clipchamp、新聞、天氣、Xbox 覆蓋層、Teams、Cortana、小工具、Skype 等，以及遙測排程工作。 | **無法復原，沒有還原功能。** 應用程式會從所有使用者與系統映像中移除；`Microsoft Store`、設定、開始功能表與執行階段會保留。建議先執行 `purge.exe` 檢視清單（不帶參數不會修改任何內容）。**僅限命令列：** `install purge --yes`（包含 OneDrive 與 Edge：`purge.exe --apply --onedrive --edge`） |

在 WinRust 桌面空白處按右鍵並啟用 **對圖示選單使用 WinRust 佈景主題**，即可讓圖示右鍵選單的最上層符合目前外觀。此選項預設關閉，下次開啟選單時生效。系統外殼命令與延伸模組子選單會維持原生行為；自行繪製項目的延伸模組仍會自行繪製。

所有變更皆可還原：解除安裝時會恢復先前的原始值。

## 風格與佈景主題

點擊工作列左端的齒輪圖示會開啟 **工作列設定**；在 **佈景主題** 頁面選擇的風格會立即套用至工作列、`rust-explorer` 檔案管理員與搜尋視窗（`Alt+Space`）：

| 風格 | 外觀特色 |
|---|---|
| **標準（Normal）** | Windows 11 藍色風格，工作列位於底部 |
| **終端機（Terminal）** | 黑底綠字、Consolas 字型、直角外框 |
| **懸浮停靠列（Floating dock）** | 置中的膠囊狀工作列；視窗最大化時會佔滿整個螢幕，Dock 會自動滑開並於滑鼠移至底部邊緣時重新出現 |
| **並排（Tiling）** | 頂端細長工作列、琥珀色輔色，圓角與標準風格相同；「並排視窗」可將開啟中的視窗左右並排 |
| **白色道路（White road）** | 淺象牙色搭配金色：工作列、面板與 `rust-settings` 背景帶有柔和的低多邊形三角紋理，部分以金線勾勒 |
| **紅寶石（Ruby）** | 深石榴紅搭配鮮明寶石紅輔色：工作列與面板呈現由上至下的平滑漸層與柔和光澤 |
| **Windows 98**（BETA） | 經典灰色配深藍輔色、直角外框、Tahoma 字型（目前僅含色彩、圓角與字型，尚無 3D 立體邊框） |
| **Windows 7**（BETA） | 類 Aero 玻璃藍與白色文字 |
| **Oxid**（BETA，作者 [@bloodyhill](https://github.com/bloodyhill)） | 由 GPU 繪製的 Liquid Glass Dock 與面板；可關閉玻璃效果 |

設定視窗也可調整工作列位置（底部、頂端、左側或右側：側邊工作列僅顯示圖示，面板會於其側邊開啟）、圖示大小與自動隱藏。按下 `Ctrl+Alt+T` 可並排開啟中的視窗。

若想讓外觀跟隨 Windows 切換，請前往 **已儲存的外觀 → 跟隨 Windows**，分別為 **淺色** 與 **深色** 選擇一組已儲存的外觀。WinRust 會依循 Windows 的**應用程式**模式（即使 Windows 的系統與應用程式模式不同）。點選 **使用固定外觀** 即可恢復原本的手動設定；直接選擇佈景主題或套用外觀也會退出自動切換模式。

選用的 `%ProgramData%\WinRust\windows-looks.txt` 內容為每行一筆 `light=<已儲存外觀名稱>` 與 `dark=<已儲存外觀名稱>`。若設定不完整或指定的外觀已被刪除，則會維持使用固定外觀。切換 Windows 模式不會改寫已儲存的外觀或手動外觀設定檔。

目前風格會儲存於 `%ProgramData%\WinRust\style.txt`。

若想使用青藍色的懸浮停靠列，可將 [Mist Teal](assets/themes/mist-teal.txt) 中的兩行內容附加至 `%ProgramData%\WinRust\themes.txt`（UTF-8 文字檔），再到 **工作列設定 → 已儲存的外觀** 選擇 **Mist Teal Light** 或 **Mist Teal Dark**。

在工作列設定的透明度區段開啟 **透明預覽背景**，可讓 `Alt+Tab` 與工作列視窗預覽的邊緣呈現半透明效果；視窗卡片、標題與即時縮圖仍維持不透明。此選項預設關閉，且與 **工作列不透明度** 彼此獨立。

## 效能測試

在單一機器上的實測結果（Windows 11 IoT Enterprise 10.0.26300、RTX 4060 Laptop、`NTFS`）。數據僅供數量級參考，非實驗室基準值。

| 測試項目 | Windows | WinRust | 差異 |
|---|---|---|---|
| 檔案搜尋（`rust-search` 搜尋整個 C: vs `dir /s` 搜尋單一資料夾） | 8,340 ms | 45 ms | **185×** · 快 99.5% |
| 同上 vs `Get-ChildItem -Recurse` | 16,200 – 28,600 ms | 45 ms | **360–636×** · 快 99.7–99.8% |
| 開啟資料夾視窗（`rust-explorer`，取 5 次中位數） | 420 ms | 60 ms | **7×** · 快 86% |
| 外殼記憶體（`topbar` + `rust-explorer` + `rs-shell` + `reshell` vs `explorer.exe`） | 366 MB | 46 MB | **8×** · 省 87% |
| 同上，加上搜尋索引（53 MB） | 366 MB | 99 MB | **3.7×** · 省 73% |
| 檔案管理員執行檔大小（已內建 ZIP 與 7z） | 3,280 KB | 1,284 KB | **2.6×** · 小 61% |
| 工作管理員執行檔大小 | 5,791 KB | 1,186 KB | **4.9×** · 小 80% |
| 工作列閒置 CPU（最佳化後之 `topbar`，單核心佔比） | 0.00–0.10%（`explorer.exe`） | 0.05–0.10% | 與檔案總管相當 |
| 複製 5,000 個小檔案、約 160 MB（`rust-explorer`：`IFileOperation` vs 自建複製引擎） | 16.3 s | 2.3 s | **7×** · 快 86% |
| 複製單一 1 GB 大檔案（同上） | 0.58 s | 0.60 s | 相當 |
| 將上述 5,000 個檔案壓縮為 ZIP（`Compress-Archive` vs `rust-explorer` 壓縮為 ZIP） | 48.4 s | 0.75 s | **64×** · 快 98% |

總結：**在速度與體積測試上快了或小了 61–99%，閒置 CPU 與單一大檔複製則與原版相當。** 說明：`rs` 搜尋的是預先建立的 `MFT` 索引（為此耗用 53 MB 記憶體），而 `dir` 與 PowerShell 是從頭掃描磁碟；測試時 `explorer.exe` 及其視窗仍在背景執行，因此記憶體節省幅度略有高估；未比較 Windows 搜尋與原生工作管理員。複製與 ZIP 測試（`cargo test -p rust-explorer --release bench -- --ignored`）是在剛寫入的資料上執行單次測試，因此雙方皆從記憶體快取讀取；本專案的 ZIP 體積略大（0.9 MB vs 0.7 MB），因為每個檔案皆由獨立核心壓縮。

### 背景負載

常駐程式在 v0.5.7 事件驅動重構前後於同一台機器上的表現：桌面閒置 60 秒期間消耗的 CPU 時間（處理程序的 `TotalProcessorTime`）、私用記憶體與開啟的控制代碼數。「重構前」為重構前最後安裝的建置版本。

| 程式 | 重構前閒置 CPU | 重構後閒置 CPU | 重構前私用記憶體 | 重構後 | 重構前控制代碼 | 重構後 |
|---|---|---|---|---|---|---|
| `topbar` | 6.3 ms/s（單核 0.63%） | 0.5 ms/s（0.05%） | 9.2 MB | 7.7 MB | 459 | 426 |
| `rs-launcher`（`Alt+Space`，隱藏狀態） | 6.3 ms/s（0.63%） | 0 | 12.7 MB | 1.4 MB | 800 | 110 |
| `rs-shell` | 2.1 ms/s（0.21%） | 0 | 1.2 MB | 1.3 MB | 95 | 102 |
| `rs`（搜尋索引服務） | 0 | 0.26 ms/s | 59.6 MB | 56.7 MB | 70 | 70 |

改進內容：工作列改為監聽視窗事件，不再每秒列舉兩次所有視窗，背景也只繪製一次而非每影格重繪；`rs-launcher` 不再每 2 秒重新整理整份處理程序清單；`rs-shell` 停止呼叫 `reg.exe` 與建立處理程序快照。上方總表中的閒置 CPU 列是以另一種方式在這次重構前測得的數據。

## 社群

<p align="center">
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-WinRust%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" height="42"></a>
</p>
<p align="center">提問、求助、點子或分享您的設定：歡迎在 Discord 與其他使用者及開發者交流（英文與俄文）。</p>

- **回報臭蟲或提出功能建議：** [開啟 Issue](https://github.com/Lemxy/WinRust/issues/new)。請附上您的 Windows 版本與已安裝的插件；若涉及安裝程式，請附上 `%ProgramData%\plugin-launcher\install.log` 結尾內容。英文或俄文皆可。
- **歡迎提交 Pull Request：** 每個 PR 請只包含一項修正或一個功能，並確認通過建置與測試（`cargo test --workspace`）。混合大量變更的大型 PR 難以審查且可能會被關閉。
- **介面翻譯**直接寫在原始碼中：使用 `common/` 中的 `t!` / `tf!` 巨集。新增語言需在該處及每段文字中補上對應標籤。

---

## 開發者指南

### 目錄結構
```text
src/            安裝程式（plugin-launcher.exe）
  main.rs         PLUGINS 插件資料表：名稱、文字、安裝／解除安裝函式、圖示
  install/        每個插件對系統的變更與還原方式（每個插件一個檔案）
  cli.rs, ui.rs   命令列與視窗介面；兩者皆呼叫同一套安裝函式
common/         winrust-common：語言切換（t!/tf!：12 種語言）、介面風格與色盤、reg.exe 輸出解析器、NTFS MFT 讀取器
plugins/        所有插件的原始碼（各自為獨立 crate）
ReShell/        reshell（桌面快速鍵、topbar 安全防護），隨 topbar 一併發布
payload.txt     嵌入安裝程式的執行檔清單，以及建置輸出位置
payload/        建置後的執行檔（不納入 git）
scripts/        建置、更新、發布腳本
```
整個專案為單一 Cargo workspace（共用同一份 `Cargo.lock`，所有執行檔皆輸出至 `target\release`）。`plugins/rust-search` 與 `plugins/chrome-rs` 因需要 `panic = "unwind"` 而獨立建置（詳見 `Cargo.toml`）。

### 新增語言
`t!("русский", "english", ja: "日本語", pt: "português", zh: "中文", tw: "繁體中文", ko: "한국어")` 與 `tf!(…)` 會依目前語言回傳對應文字。俄文與英文為必填；其他語言標籤（`ja:`、`pt:`、`zh:`、`cs:`、`es:`、`de:`、`fr:`、`tr:`、`tw:`、`ko:`）為選填，缺漏時會顯示英文。完整語言清單定義於 `common/src/lib.rs` 的 `Lang` 列舉。

### 建置
需要 Windows x64 環境與 Rust stable（1.88+，MSVC 工具鏈）。
```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```
輸出結果：`target\release\plugin-launcher.exe`（內含所有插件執行檔）。重新建置前請先關閉正在執行的安裝程式。測試命令：`cargo test --workspace`（另需在 `plugins\rust-search` 內執行 `cargo test`）。CI 會在每次推送時執行相同檢查（`.github/workflows/build.yml`）。

| 腳本 | 用途 |
|---|---|
| `build-all.ps1` | 完整建置：插件 → `payload\` → 安裝程式 |
| `build-plugins.ps1` | 僅建置插件 → `payload\`（不重新建置安裝程式） |
| `update-plugin.ps1 <plugin>` | 在不重建安裝程式的情況下，重新建置並重新安裝單一已安裝的插件（會透過 UAC 要求系統管理員權限） |
| `user-mode.ps1`, `dev-update.ps1` | 開發者模式：從 `%LOCALAPPDATA%` 啟動 `topbar`、`rust-explorer`、`rs-shell` 與 `reshell`（覆蓋於 `explorer.exe` 上方），無須管理員權限即可替換 |
| `check.ps1` | 對三個專案執行 clippy 與測試；AI 代理開發說明請參閱 [AGENTS.md](AGENTS.md) |
| `bench.ps1` | 執行搜尋與工作管理員效能基準測試 |
| `publish.ps1`, `release.ps1` | 提交並推送程式碼；發布含 `WinRust.exe` 的 GitHub Release |

### 命令列
請在**以系統管理員身分執行**的終端機中執行：
```text
plugin-launcher list
plugin-launcher install <plugin>... --yes （指定一或多個插件名稱，或以 `all` 安裝預設元件；未加 --yes 時僅會顯示警告）
plugin-launcher install <plugin>...|all --dry-run --json
plugin-launcher update <plugin>|all        （從執行檔旁的 payload\ 重新安裝）
plugin-launcher uninstall <plugin>
plugin-launcher rollback --yes             （移除所有元件）
plugin-launcher try [minutes]              （從暫存資料夾試用工作列 15 分鐘，結束後恢復原狀）
plugin-launcher autoupdate                 （立即執行一次更新檢查，與 WinRust-update 排程工作相同）
```

安裝前可執行 `plugin-launcher install rust-explorer topbar --dry-run --json`。它會在 stdout 輸出包含 `components` 陣列的 JSON 物件，每筆項目包含從 1 開始的 `order`、`name` 與 `warning`。例如即使把 `topbar` 寫在後面，清單仍會將 `topbar` 排在 `rust-explorer` 之前，這正是 `install` 處理所選元件的順序。實際安裝時會略過已經安裝的元件。預覽模式不會變更任何設定或檔案（包含安裝程式語言）。請勿將這兩個旗標與 `--yes` 或 `--lang` 同時使用。

若要在全新批次安裝中一併納入 `rust-explorer`，請執行 `plugin-launcher install all rust-explorer --yes`。若 `topbar` 已經安裝，則可單獨安裝 `rust-explorer`。
同一條命令指定多個插件時，會依資料表順序安裝（`topbar` 先於 `rust-explorer`）；單一項目失敗不會停止其餘項目。結束代碼：`0` 成功、`1` 錯誤（至少有一個插件失敗）、`2` 參數錯誤或未加 `--yes`。不帶參數執行時會開啟圖形視窗。安裝記錄檔位置：`%ProgramData%\plugin-launcher\install.log`。

### 原生桌面相容模式

對於需要依賴 Windows 檔案總管桌面的動態桌布引擎與桌面整理工具，WinRust 支援選用的[原生桌面模式](docs/native-desktop.md)：保留 WinRust 工作列與工具，同時讓 Windows 管理桌面圖示與選單。

### 新增插件
1. 在 `plugins/<name>` 建立 crate，並加入根目錄 `Cargo.toml` 的 `members`。
2. 在 `payload.txt` 新增一行。
3. 新增 `src/install/<name>.rs`，實作安裝與解除安裝函式配對（並在 `src/install/mod.rs` 加入 `mod` 宣告）。變更前請先備份原始數值，以便解除安裝時復原。
4. 在 `src/main.rs` 的 `PLUGINS` 加入一筆項目；視窗介面、視窗高度與命令列皆會自動套用。

## 授權條款

您可自行選擇依據 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE) 條款授權使用本專案。

---

<p align="center">
  <img src="assets/logo.svg" alt="" width="42"><br>
  <sub>以 Rust 打造 · <a href="https://discord.gg/5H4r7kBsxP">Discord</a> · <a href="https://github.com/Lemxy/WinRust/issues/new">回報問題</a> · 若 WinRust 對您有幫助，歡迎為儲存庫點一顆星</sub>
</p>
