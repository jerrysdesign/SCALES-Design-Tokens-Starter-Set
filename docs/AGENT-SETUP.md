# 與 AI 代理 (Agents) 協作

SCALES 被設計為與 AI 代理一起運作。本指南說明了如何設定代理輔助工作流程，無論您是否有使用 Figma 或是 Tokens Studio。

Angets 不會取代 Figma 或 Tokens Studio。Angets 負責在 JSON 層級上運作，並協助您擴充、驗證、維護 Token 結構，並加快您的工作速度。

---

## 代理能用 SCALES 做些什麼

- 根據所有規範驗證 token 檔案 (`skills/validate.md`)
- 按照結構化流程新增品牌 (`skills/add-brand.md`)
- 在現有品牌中新增色板顏色 (`skills/add-color.md`)
- 新增斷點級距 (`skills/add-breakpoint.md`)
- 回答有關架構和規範的問題
- 審查 token 檔案，揪出不一致之處、失效的引用或命名問題

---

## 先決條件

- 能夠讀取和寫入存儲庫中檔案的 AI Angets
  - 建議使用：[Claude Code](https://claude.ai/code)、Cursor 或 GitHub Copilot Workspace
- 可以存取存 repo 中的 `tokens/tokens.json`
- Anget 能夠讀取 `CLAUDE.md`、`docs/ARCHITECTURE.md`、`docs/CONVENTIONS.md` 和 `skills/` 資料夾

設定時，完全不需要額外的工具或編譯流程 (build pipeline)。

---

## 推薦工作流程

### 選項 A — 代理 + Tokens Studio (推薦)

使用 Tokens Studio 作為您的 Figma-sync 同步層，並讓代理在 JSON 檔案上進行結構性工作。

```
Figma  ←→  Tokens Studio  ←→  tokens/tokens.json  ←→  Agent
```

1. 讓 Anget 依照 skills 的指示，進行結構性變更 (新品牌、新顏色、新斷點）
2. 執行 `/validate` 以確認結果沒問題
3. 將更新後的 `tokens.json` 引入到 Tokens Studio
4. 同步到 Figma

這可以保持 Tokens Studio 作為 Figma 的唯一資料來源，同時將繁重的 JSON 檔案處理工作交給 agents 處理完成。

### 選項 B — 僅使用代理 (無 Figma)

如果您是在沒有 Figma 的純程式碼環境中工作：

1. 讓您的 agent 讀取 `tokens/tokens.json`
2. 使用 `skills/` 中的 skill 檔案作為任務指引
3. 在每次更改後執行 `/validate`
4. 將輸出的 token 引入到您的編譯流程（例如 Style 辭典)

---

## 如何給予代理上下文 (Context)

在開始任何任務之前，請將 anget 引導至以下檔案：

```
CLAUDE.md                  ← 從這裡開始
docs/ARCHITECTURE.md       ← 級距模型與結構
docs/CONVENTIONS.md        ← 命名、型別與格式規則
skills/[relevant-skill].md ← 要執行的任務
```

大多數的 angets (Claude Code, Cursor) 如果發現專案根目錄有 `CLAUDE.md`，就會自動讀取它。

---

## 執行 skill

skill 是以純 Markdown 編寫的逐步任務指引。任何能讀取檔案的 anget 都可以遵循。

在 Claude Code 中的範例：
```
read skills/add-brand.md and follow the steps
```

在 Cursor 或 Copilot 中的範例：
```
follow the instructions in skills/add-brand.md
```

在對 `tokens/tokens.json` 進行任何更動之前，anget 將會詢問釐清性質的問題 (品牌名稱、顏色、字體等)。

---

## 驗證 (Validation)

在對 `tokens/tokens.json` 進行變更後，務必執行驗證。

```
read skills/validate.md and run all checks against tokens/tokens.json
```

validate skill 驗證會檢查以下項目：
- 失效的 Token 引用
- 組合 Token (Compound tokens)
- 缺少的 `$type`
- 小寫十六進位色碼 (hex)
- 沒有單位的 Sizing token
- 敘述的格式問題
- Mode 對等性 (暗/亮色模式平衡)
- 品牌結構對等性

---

## 限制

Agents 是輔助指南，而不是完全自主系統。請記住以下事項：

- **Color palette generation** — agents 可以幫忙色票填色結構，但生成感知上平衡的色階是不可靠的。在使用這些生成的色彩數值前，務必以肉眼審查。
- **Tokens Studio sync** — 代理會直接寫入 `tokens.json`。在代理進行更改後，一定要在 Tokens Studio 中重新同步以保持 Figma 在最新狀態。
- **NO build pipeline included** — SCALES 並未附帶 Style Dictionary 或任何轉換器設定檔。如果您需要 CSS 變數或其他輸出，相關設定需由您自行完成。
