# oh-my-pele

一份架構圖工具的設計提案，規劃用 [Pele](https://pele.run/) 在本機產生多層次圖表，並支援 [`.omm` 格式](https://github.com/oh-my-mermaid/oh-my-mermaid)。這是獨立的社群專案。

> **專案狀態：** 早期雛形。本儲存庫目前只有文件；尚未發布實作、套件、CLI 或公開 API。

**資料處理範圍**　本機渲染只涵蓋最後的繪圖步驟。將原始碼交給 AI 服務前，請先確認掃描範圍與模型執行位置。分享圖表前請移除憑證、客戶資料和內部主機名稱。

## 總覽

oh-my-pele 的目標，是把 AI 輔助的程式碼庫架構掃描，與本機圖表渲染結合。目前陳述的範圍有三部分：

- 以 AI 輔助掃描程式碼庫，並從多個層次描述其架構；
- 與 oh-my-mermaid 使用的 `.omm` 架構文件格式保持相容；
- 以 Pele 在本機渲染圖表，而不是依賴遠端渲染服務。

由於目前還沒有實作，本 README 會區分「陳述的方向」與「已經存在的功能」。等具體行為進入儲存庫後，會再更新。

## 預計功能重點

以下是從專案描述推導出的設計目標，並非目前已實作的功能：

- **AI 輔助架構掃描** — 分析程式碼庫並產生架構文件。
- **多層次圖表** — 同時呈現高階結構與更細緻的巢狀元件。
- **本機渲染** — 使用 Pele 在本機渲染相容於 Mermaid 的圖表。
- **`.omm` 相容性** — 與 oh-my-mermaid 生態產生的架構文件互通。

## 為何用 Pele 在本機渲染

Pele 適合程式碼庫文件流程，因為它會同步把 Mermaid 渲染成 SVG，而且沒有執行期相依。它的 `render()` 可在 Node.js 20 以上、不需要瀏覽器的環境執行，並會以行與列回報語法錯誤。因此可以在 CLI 執行或建置步驟中驗證並渲染圖表，不必把原始碼送到遠端渲染服務。

這些是 Pele 的特性，不是 oh-my-pele 目前已實作的功能。`render()`、`parse()`、`PeleError` 與僅供瀏覽器使用的 `mount()`，請見 [Pele API 參考](https://pele.run/api)。

## 紙上驗收：跟著一筆訂單切換兩層視圖

以下用虛構書店說明預期行為。[C4 官方圖示指南](https://c4model.com/diagrams) 區分系統周圍的互動關係和系統內部的容器。

| 想回答的問題 | 圖上應該看得到什麼 |
| --- | --- |
| 誰接到訂單？ | 讀者向書店送出訂單，書店向外部金流服務要求付款授權。 |
| 哪個部分寫入訂單？ | 書店內的網頁應用程式呼叫訂單 API，由 API 寫入資料庫並連到同一個外部金流服務。 |

切換兩張圖時，請檢查顧客、書店邊界和外部金流服務能否一一對應。若放大後金流服務跑到書店裡面，兩張圖描述的架構就不一致。這個例子是檢視器的驗收構想，沒有預設 `.omm` 的語法。

## 安裝

目前沒有可安裝的版本。儲存庫還沒有套件清單、可執行檔，或可驗證的安裝說明。

若想在本機檢視專案雛形：

```sh
git clone https://github.com/tboydar/oh-my-pele.git
cd oh-my-pele
```

## 使用方式

目前沒有支援的使用流程。具體來說，本儲存庫尚未實作 CLI 指令、函式庫進入點、設定選項或 AI 工具技能。

等實作加入後，本節應記錄已驗證的指令，並包含最小可用的端到端範例。

## 專案結構

目前追蹤的儲存庫只有：

```text
.
├── README.md
└── README.zh-TW.md
```

尚無原始碼、測試、範例或設定目錄。

## 生態與既有方案

評估或實作 oh-my-pele 時，以下專案值得參考。它們都是獨立專案；列出並不代表隸屬或背書。

| 專案 | 關係 |
| --- | --- |
| [pele](https://github.com/obsidianmd/pele) | 預計使用的本機 Mermaid-to-SVG 渲染引擎。 |
| [awesome-pele](https://github.com/tboydar/awesome-pele) | Pele 工具、coding agent 技能、CLI 與整合的精選清單。 |
| [oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid) | `.omm` 架構文件格式與相關 AI 輔助圖表流程的專案。 |
| [pele-skill](https://github.com/jpmanson/pele-skill) | 在 Node.js 中以 Pele 把 Mermaid 渲染成 SVG 的 agent 技能；可作為 coding tool 整合的既有方案。 |
| [Pele Board](https://github.com/ossianravn/pele-agent-plugin) | Claude Code 與 Codex 的即時圖表看板；與呈現 agent 產出架構圖的流程相鄰。 |
| [diagramist](https://github.com/beshoysabri/diagramist) | 同時用 Mermaid.js 與 Pele 驗證圖表的 CLI 與 VS Code 檢查器；與未來的驗證步驟相關。 |

## 常見問題

### oh-my-pele 已經可以使用了嗎？

不行。本儲存庫是初始雛形，沒有實作程式碼，也沒有發布版本。

### oh-my-pele 與 Obsidian 有關聯嗎？

沒有。專案描述明確指出它不是 Obsidian 官方專案。它預計使用 Pele，而 Pele 維護於 `obsidianmd` GitHub 組織。

### oh-my-pele 會取代 oh-my-mermaid 嗎？

不會。陳述的目標是與 `.omm` 相容，而不是取代 oh-my-mermaid。

### 設定範例在哪裡？

目前還沒有設定格式。等實作定義出真實、可測試的選項後，再加入設定範例。

### oh-my-pele 可以在沒有瀏覽器的情況下渲染圖表嗎？

這是陳述的方向：在真正的本機 Node.js 程序中，使用 Pele 的同步 `render()`。本儲存庫目前還沒有這種整合。

## 授權

本儲存庫尚未加入授權檔案。
