# SCALES

**專為您的設計系統準備的 Design token 樣板。**

SCALES 為您提供一套可以直接投入生產、結構化的 token 集合，讓您無需從零開始。它是專為使用 Figma 和 Token Studio 的設計團隊所設計，並由 Marco-Christian Krenn 圍繞 X-tier 層級架構概念所建立。

---

## 內容包含什麼

- 支援多品牌的 token 架構，內含兩個示範品牌 (brandA, brandB)
- 支援開箱即用的 Light/Dark mode
- 涵蓋全球通用的尺寸級距，作為所有尺寸和間距值的基礎
- 完整的排版字級與支援響應式的斷點結構
- 符合 W3C DTCG 規範的 token 格式 — 與 Zeroheight、Style Dictionary 等工具相容
- 專為並管理於 [Tokens Studio for Figma](https://tokens.studio/)

---

## 架構

SCALES 建立在 X-tier 的層級模型上。每一層級都有明確的職責：

```
scaling/factors    → 全局通用尺寸級距 (獨立於品牌之外)
brand/[brandX]/*   → 品牌專屬基礎元素 (color 色彩, font 字體, shape 形狀)
breakpoint/[bp]/*  → 情境 tokens (dimension 尺寸, typescale 排版字級, border 邊框, grid 網格, layout 佈局)
mode/dark|light    → Light 與 Dark mode 色彩對應
alias/*            → PUBLIC API — 只有被產品實際使用的層級
```

只有 `alias/` 層級是被產品 release 的及使用的。所有其他層級的目的在於保持系統具備可擴展性、易於維護，且可輕易切換品牌。

如需完整詳細資訊，請參見 [ARCHITECTURE.md](./ARCHITECTURE.md) 和 [CONVENTIONS.md](./CONVENTIONS.md)。

---

## 開始使用

1. 在 [Tokens Studio for Figma](https://tokens.studio/) 中開啟 `tokens.json` 檔案
2. 探索 token 結構並將其連接到您的 Figma library
3. 將 `brand/brandA/*` 替換成您自己的品牌顏色、字體與形狀
4. 在您的組件中使用 `alias/*` tokens — 這些是您的 stable public API

---

## 與 AI agents 協作

SCALES 內建 agent 可讀取的文件以及可執行的 skill 檔案：

- [`ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — 級距模型、引用鏈、token 結構
- [`CONVENTIONS.md`](./docs/CONVENTIONS.md) — 命名、數值格式、結構規則
- [`AGENT-SETUP.md`](./docs/AGENT-SETUP.md) — 如何設定 agent 輔助工作流程
- [`CLAUDE.md`](./CLAUDE.md) — 給 Claude Code 與相容 agents 的指令

任何可以讀取這些檔案的 agent，都能具備足夠的 context 來正確地擴充 token 系統。

`skills/` 資料夾中包含任何 agent 或工具都可以執行的逐步任務指引 — 這些都是純 markdown 格式，不綁定特定工具。只要引導您的 agent 讀取相關檔案，它就能擁有正確完成任務所需的所有資訊。

| Skill | 目的 (Purpose) |
|-------|---------|
| [`skills/validate.md`](./skills/validate.md) | 根據所有規範驗證 `tokens/tokens.json` |
| [`skills/add-brand.md`](./skills/add-brand.md) | 在系統中新增一個新品牌 |
| [`skills/add-color.md`](./skills/add-color.md) | 在現有品牌中新增一個色板顏色 |
| [`skills/add-breakpoint.md`](./skills/add-breakpoint.md) | 新增一個斷點級距 |

如果您使用 **Claude Code**，這些 skill 同時可以做為指令 (slash commands) 使用：`/validate`、`/add-brand`、`/add-color`、`/add-breakpoint`。

---

## 備註

- 這只是一套啟動樣板 (starter set) — 沒有包含 Style Dictionary 設定或是編譯流程 (build pipeline)
- 在 `tokens.json` 中的 `$themes` 和 `$metadata` 區段是 Figma/Token Studio 的設定檔，不該被手動編輯
- 歡迎提供回饋和貢獻 — 如果您發現任何問題，請開啟一個 issue

---

## 回饋

如果您有任何回饋或注意到任何問題，我都會很樂意聽取您的意見。
