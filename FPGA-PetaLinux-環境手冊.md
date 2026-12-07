# FPGA + PetaLinux 開發環境手冊

適用電腦:Windows 11(使用者 `audi1`)。本手冊只記錄開發環境分工與工具安裝狀態,不含特定專案或板子的設定。

最後更新:2026-12-07

---

## 給 Claude 的規則

1. 開始 FPGA / PetaLinux 相關工作前先讀本手冊。
2. 本手冊列出的工具:有檢查指令的直接檢查,不詢問使用者是否已安裝。
3. 本手冊目前沒有標示「已同意安裝」的項目;缺少的工具安裝前先問使用者。
4. 發現新工具或版本、路徑變更時,更新本手冊並 push。

---

## 1. 環境分工

| 項目 | 執行位置 | 內容 |
|---|---|---|
| PetaLinux | VMware 內 Ubuntu 20.04 VM | petalinux-create/config/build、build script、embedded C 應用與驅動 |
| Vivado / Vitis | 原生 Windows(不在 VM 內) | Verilog/SystemVerilog RTL 存在 Windows 端 Vivado 專案 |

版本與檢查指令:

- Vivado / Vitis 2025.2:安裝於 `C:\AMDDesignTools\2025.2\`(2026-11-19 確認),檢查:`ls /c/AMDDesignTools/2025.2/Vivado/bin/vivado.bat /c/AMDDesignTools/2025.2/Vitis/bin/xsdb.bat`(Git Bash)
  - 目錄結構與 2022.2 相反:版本目錄在上層,`<安裝根>\2025.2\Vivado\bin`、`<安裝根>\2025.2\Vitis\bin`(2022.2 為 `C:\Xilinx\Vivado\2022.2\bin`)。寫腳本找工具時兩種結構要分開處理。
  - xsdb 在 `Vitis\bin\xsdb.bat`(`Vivado\bin\xsdb.bat` 也有);`[version]` 回傳 `2025.2`,隨附 hw_server v2025.2(2026-11-19 實測 `connect; targets` 可執行)。
  - `C:\Xilinx\2025.2\Vitis\` 只有空的 `bin`,不是完整安裝,不要用。
- Vivado / Vitis / Vitis HLS 2022.2:安裝於 `C:\Xilinx\`(2026-11-11 確認),檢查:`ls /c/Xilinx/Vivado`(Git Bash)
- PetaLinux:版本未記錄(待實測後補)

2022.2 → 2025.2 版本差異(本機安裝檔目錄比對,2026-11-19):

| 項目 | 2022.2 | 2025.2 | 備註 |
|---|---|---|---|
| Aurora 64B66B IP | v12.0 | v13.0 | 依 13.0 instantiation template 比對,master/slave port 名稱與 v12.0 相同 |
| VIO IP | v3.0 | v3.0 | 不變 |
| lwIP 函式庫(embeddedsw) | `lwip211`(v1.5~v1.8) | `lwip220`(v1.0~v1.3) | lwIP 2.1.1 → 2.2.0;BSP 設定名稱是否改動未確認 |
| XSCT | 主要腳本工具 | 仍隨附(`Vitis\bin\xsct.bat`),啟動時提示改用 Python CLI(`vitis -i` 互動、`vitis -s <script>` 腳本) | 舊 xsct 腳本在 2025.2 是否完全相容未確認 |
| xsdb | `Vitis\2022.2\bin\xsdb.bat` | `2025.2\Vitis\bin\xsdb.bat` | 用法不變 |

已知限制:

- Vivado / Vitis(xsct)/ xsdb 2022.2 不支援含中文的路徑(2026-11-11 實測:Vivado `Failed to open zip archive ...hwdef`)。專案放在中文路徑下時,build 與 xsdb 下載改在 ASCII 目錄(例:`%TEMP%\zcu102_build`)進行,產出再拷回專案。
- Python 2 工具（例：AMD BoardUI）遇到中文名稱的 COM port（藍牙序列埠）會 UnicodeEncodeError：先在裝置管理員停用或移除該 port。

## 2. 安裝狀態

| 工具 | 狀態 | 檢查指令 | 缺少時 |
|---|---|---|---|
| WSL | 未安裝(2026-09-11 首次確認,2026-11-03 再確認) | `wsl --status`(未安裝時提示執行 `wsl.exe --install`) | 安裝前先問使用者 |
| cocotb / UVM(硬體驗證框架) | 未安裝 | 未記錄 | 安裝前先問使用者 |
| Tera Term(序列終端機,板測主控台截圖用) | 已安裝 5.7.1(2026-11-20,使用者同意;winget `TeraTermProject.teraterm`),路徑 `%LOCALAPPDATA%\Programs\teraterm5\`(`ttermpro.exe`、巨集 `ttpmacro.exe`) | `Test-Path "$env:LOCALAPPDATA\Programs\teraterm5\ttermpro.exe"` | `winget install --id TeraTermProject.teraterm -e` |
| vivado-mcp(Claude 操作 Vivado 的 MCP server) | 已安裝(2026-11-18),user scope,`C:\tools\vivado-mcp\vivado-mcp-server.exe --stdio-bridge`,`VIVADO_PATH=C:\tools\vivado-mcp\vivado_wrap.bat` | `claude mcp get vivado-mcp`(應顯示 Connected) | 見第 3 節 |
| amd-doc-search(AMD 線上文件搜尋 MCP) | 已安裝(2026-11-18),user scope,HTTP `https://ross.amd.com/mcp/doc-search`,不需登入 | `claude mcp get amd-doc-search` | `claude mcp add --transport http amd-doc-search https://ross.amd.com/mcp/doc-search --scope user` |
| Vivado skills | 已安裝於 `C:\Users\audi1\.claude\skills\`:vivado-rtl-lint、vivado-rtl-elaboration-analysis、vivado-simulate-rtl、vivado-revision-control(2022.2 可用;simulate 的 UVM/coverage 在 2022.2 未測) | `ls ~/.claude/skills` | — |

## 3. vivado-mcp 與查文件(2026-12-07 實測)

### 3.1 vivado_wrap.bat(不可刪)

- Claude 啟動的子程序都帶 `NoDefaultCurrentDirectoryInExePath=1`,Vivado 因此叫不動自己產生的 `compile.bat`/`runme.bat`,`launch_simulation` 報 `[Common 17-180] Spawn failed: Broken pipe`(2026-11-18 證實;`launch_runs` 同機制,推測同樣受影響)。
- `vivado_wrap.bat` 先清掉此變數再 `call "C:\Xilinx\Vivado\2022.2\bin\vivado.bat" %*`。換 Vivado 版本時改這行路徑。
- 目前只包 2022.2。2025.2 專案若要經 MCP 操作,需另建 wrapper 指向 `C:\AMDDesignTools\2025.2\Vivado\bin\vivado.bat`(未建立)。
- 從 Claude 的 shell 直接跑 Vivado(不經 MCP)時,先 `Remove-Item Env:NoDefaultCurrentDirectoryInExePath`(PowerShell)。
- 更新 MCP server:下載新版 exe 覆蓋 `C:\tools\vivado-mcp\vivado-mcp-server.exe`。

### 3.2 跨 session 共用 Vivado

- 架構:每個 Claude session 各啟一份 `vivado-mcp-server.exe --stdio-bridge`,全部接到同一個常駐 daemon(`127.0.0.1:18090`);Vivado 掛在 daemon 下,不屬於任何 Claude session。
- 要用 Vivado 前先 `vivado_list_sessions`;有現成 session 時直接用它的 `session_id` 呼叫 `vivado_execute`(不必 `vivado_connect`)。開它的 session 結束後 Vivado 仍存活、可續用。
- 同一 Vivado 同時收到多個指令會排隊,依序執行。
- 注意:
  - 一個 Vivado 只開一個專案:`vivado_list_sessions` 看不出開啟者與已開專案,以本 session `vivado_start` 取得的 session_id 判斷哪些是自己開的。只有不依賴已開專案的唯讀查詢(`help`、IP catalog 屬性如 `get_ipdefs`)可沿用別人的 Vivado;改專案、跑 run、查本專案 IP 只在自己開的 Vivado 上做,不在其他 Vivado 上 `open_project`/`close_project`。
  - 沿用前先 `vivado_status`:有指令執行中或排隊時改自己開,不排在長指令後面等。沿用的 Vivado 中途消失就自己開,不對同一 session_id 重試。
  - 同一 session 2 分鐘內重送相同指令會回 `SKIPPED (duplicate)` 與上次結果。改設計後 2 分鐘內重跑同一條 `report_*` 可能拿到舊結果,回傳若標 `SKIPPED (duplicate)` 就不可採用。(`version` 實測;`report_*` 是否同樣適用、如何繞過皆未實測)
  - Vivado 不隨 session 結束:自己開的在回報任務完成前,經 `vivado_status` 確認無執行中與排隊指令後 `vivado_stop`。
  - 清單出現無人認領、長時間閒置的 Vivado(開啟方 session 中斷未關)時,回報使用者決定是否 `vivado_stop`/`vivado_cleanup`,不自行關閉。
  - 前一條指令出錯時佇列可能被清空(工具說明,未實測)。
  - 未測:daemon 重啟後清單是否保留;使用者手動開的 GUI 需先在 Tcl Console 執行 `webserver -start -port 8088 -key none`,再 `vivado_connect webserver_url=http://localhost:8088`(未實測)。
- 預設 Tcl 模式;Windows 版沒有截圖(`vivado_display` 僅 Linux)、沒有 `vivado_ssh`/`vivado_lsf`。

### 3.3 查文件順序(依問題類型,版本以專案使用的 Vivado 版本為準)

| 問題類型 | 順序 |
|---|---|
| Tcl 指令語法、參數 | vivado-mcp `help <指令>` → 官網該版 UG835 |
| IP 參數、範圍、預設值、版本號 | 本專案 IP:專案 `.xci`,或在自己開、已開本專案的 Vivado 上 `report_property [get_ips ...]`;IP 一般屬性:`get_ipdefs`(可沿用共用 Vivado);版本號:本機 `<Vivado>\data\ip\xilinx\<ip>_v<x>_<y>` |
| IP 行為、限制、設計指引 | 先確認 IP 版本 → amd-doc-search 查 PG → 版本號不同時看 PG 修訂紀錄並標明可能差異 |
| 晶片、硬體(TRM、暫存器、DS、板卡 UG) | amd-doc-search(不加 version)→ 官網 |
| 流程、方法論(UG949、UG903、UG900、Vitis、PetaLinux UG) | 官網該版 `docs.amd.com/r/<版本>-English/...` → amd-doc-search 最新版當參考並標明 |
| 已知問題 | amd-doc-search 查 Answer Record,依內文 Version Found/Resolved 判斷 |

- amd-doc-search 收錄範圍(2026-11-18、2026-12-07 實測):
  - 工具 UG(UG835/UG900/UG949 等):2023.1~2026.1,沒有 2022.2。
  - PG:每份只收最新版,沒有 version 欄位。最新 PG 對 2022.2 IP:DDR4 PG150 v2.2 同版;IBERT US GTH PG173 v1.4 同版;Zynq US+ PS PG201 v3.5 對 2022.2 的 v3.4(另有 v3.3);Aurora 64B66B PG074 v13.0 對 v12.0。
  - 晶片手冊(UG1085、UG1087、DS891 等)不分版本。
  - Answer Record 的 metadata 版本不可靠(例:AR66183 標 2015.4–2016.3,內文更新到 2024.2)。
  - 不使用 `version` 篩選:篩不掉 PG;篩 2022.2 得到不相關結果。
  - 查詢內容會送到 AMD 伺服器。
- 本機 `C:\Xilinx\Vivado\2022.2\doc\eng\man`:純文字、無副檔名,只有 `help` 輸出後段(Description/Arguments/Examples),沒有 Syntax 與參數表;不開 Vivado 時可讀,要完整參數用 `help`。
- DocNav(`C:\Xilinx\DocNav`)已安裝但沒有下載任何手冊,不能當離線來源。
- 官網該版頁面用 firecrawl 抓;抓不到(例:PG150 修訂紀錄頁)改用 Claude in Chrome。
- IBERT UltraScale GTH 的文件是 PG173;PG132 是 7 Series GTX。
