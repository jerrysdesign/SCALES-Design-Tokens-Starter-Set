# Claude Instructions — SCALES (Claude 指南 — SCALES)

SCALES is a design token boilerplate. This repository contains an X-tier token system based on a concept by Marco-Christian Krenn. Read ARCHITECTURE.md and CONVENTIONS.md before making any changes.
// (SCALES 是一個 Design token 的擴充樣板。此儲存庫包含一個基於 Marco-Christian Krenn 概念的 X-tier Token 系統。在進行任何更動之前，請先閱讀 ARCHITECTURE.md 和 CONVENTIONS.md。)

## What this repo is (這個儲存庫是什麼)

SCALES is a design token boilerplate built around a brand-swappable, breakpoint-aware, mode-adaptive X-tier token architecture. The system is managed in Figma via Token Studio and exported as `tokens.json`.
// (SCALES 是一個圍繞著可切換品牌、支援斷點、適應多種模式的 X-tier Token 架構所建立的 Design token 樣板。本系統透過 Token Studio 在 Figma 中進行管理，並匯出為 `tokens.json`。)

## The only file that matters (唯一重要的檔案)

`tokens.json` — all tokens live here. The `$themes` and `$metadata` sections are Figma/Token Studio configuration. Do not edit them manually.
// (`tokens.json` — 所有的 tokens 都存在於此。`$themes` 和 `$metadata` 區塊是 Figma/Token Studio 的設定檔。請勿手動編輯它們。)

## Rules (規則)

### Never touch (絕對不要更動)
- `$themes` — Figma Token Studio configuration (IDs, theme compositions)
  // (`$themes` — Figma Token Studio 設定 (IDs、主題組合))
- `$metadata` — Token Studio metadata
  // (`$metadata` — Token Studio 詮釋資料 (metadata))
- The internal structure of `alias/*` without also updating the corresponding `mode/*` or `breakpoint/*` tokens it references
  // (在未同時更新其所引用的對應 `mode/*` 或 `breakpoint/*` tokens 的情況下，不要更動 `alias/*` 的內部結構)

### Always follow (務必遵守)
- Tier reference direction: `scaling/factors` → `brand` → `breakpoint` → `mode` → `alias`
  // (層級引用方向：`scaling/factors` → `brand` → `breakpoint` → `mode` → `alias`)
- Token types from CONVENTIONS.md — never invent new `$type` values
  // (使用 CONVENTIONS.md 中的 Token 類型 — 絕對不要發明新的 `$type` 值)
- Hex colors in UPPERCASE
  // (十六進位色碼 (Hex colors) 必須大寫)
- `$description` values in lowercase with no trailing spaces
  // (`$description` 的值必須小寫，且結尾不留空白)
- No compound tokens (a node cannot have both `$value` and non-`$` children)
  // (禁止組合 Token (Compound tokens) (一個節點不能同時擁有 `$value` 和非 `$` 結尾的子節點))
- Every token must have `$type`
  // (每個 Token 都必須擁有 `$type`)

### When adding a new brand (新增品牌時)
- Duplicate `brand/brandA/*` structure completely
  // (完整複製 `brand/brandA/*` 的結構)
- Both `brand/[x]/color`, `brand/[x]/font`, and `brand/[x]/shape` must be present
  // (`brand/[x]/color`、`brand/[x]/font` 和 `brand/[x]/shape` 必須同時存在)
- The full `brand.color.role.*` structure is required — the mode tier depends on it
  // (需要完整的 `brand.color.role.*` 結構 — mode 層級依賴於它)
- See ARCHITECTURE.md → "Adding a New Brand"
  // (請參閱 ARCHITECTURE.md → "Adding a New Brand" (新增品牌))

### When editing colors (編輯顏色時)
- Changes to `brand.color.palette.*` do not automatically propagate — check `brand.color.role.*` references
  // (對 `brand.color.palette.*` 的更動不會自動生效 — 請檢查 `brand.color.role.*` 的引用)
- Changes to `brand.color.role.*` may affect mode tokens — verify `mode/dark` and `mode/light`
  // (對 `brand.color.role.*` 的更動可能會影響模式 tokens — 請驗證 `mode/dark` 和 `mode/light`)
- `highEmphasis` and `lowEmphasis` are intentionally swapped between light and dark mode
  // (`highEmphasis` 和 `lowEmphasis` 在亮色與暗色模式之間是刻意互換的)

### When editing dimensions (編輯尺寸時)
- All values in `scaling/factors` affect the entire system — change with care
  // (`scaling/factors` 中的所有值都會影響整個系統 — 請謹慎更改)
- `breakpoint/lg/dimension` maps factors to size/space — not all factor steps are used (intentional non-linear scale)
  // (`breakpoint/lg/dimension` 將 factors 對應至尺寸/間距 — 並非所有的 factor 級距都會被使用（這是一種刻意使用的非線性縮放比例）)

## Validation checklist (驗證清單)

Before committing changes, verify:
// (提交更改之前，請驗證：)

1. No broken references — every `{token.path}` resolves to a defined token
   // (沒有失效的引用 — 每個 `{token.path}` 都能解析為已定義的 token)
2. No compound tokens
   // (沒有組合 Token (compound tokens))
3. Every token has `$type`
   // (每個 token 都擁有 `$type`)
4. All hex colors are UPPERCASE
   // (所有十六進位色碼都是大寫)
5. No `$description` values start with a capital letter or end with a space
   // (沒有任何 `$description` 的值以大寫字母開頭或以空白結尾)
6. `mode/dark` and `mode/light` define the same set of tokens
   // (`mode/dark` 和 `mode/light` 定義相同的一組 tokens)
7. Both `brand/brandA` and `brand/brandB` (and any additional brands) have identical internal structure
   // (`brand/brandA` 和 `brand/brandB` (以及任何額外的品牌) 擁有相同的內部結構)

## Architecture reference (架構參考)

```
scaling/factors    → global dimension scale (全局通用尺寸縮放比例)
brand/[brandX]/*   → brand-specific primitives (color, font, shape) (品牌特定基礎元素：色彩、字體、形狀)
breakpoint/lg/*    → context tokens (dimension, typescale, border, grid, layout) (情境 tokens：尺寸、排版字級、邊框、網格、佈局)
mode/dark|light    → color mappings per mode (各模式的色彩對應)
alias/*            → PUBLIC API — only this tier is consumed by products (內部共用 API — 只有此層級會被產品所使用)
```

Full documentation: ARCHITECTURE.md | CONVENTIONS.md
// (完整文件：ARCHITECTURE.md | CONVENTIONS.md)

## Skills (技能)

Skill files live in `skills/`. Each skill guides an agent through a specific task:
// (Skill 檔案位於 `skills/` 中。每個 skill 都會引導 agent 完成一項特定任務：)

| Skill (技能) | Purpose (目的) |
|-------|---------|
| `skills/validate.md` | Validate `tokens/tokens.json` against all conventions (根據所有規範驗證 `tokens/tokens.json`) |
| `skills/add-brand.md` | Add a new brand to the system (在系統中新增一個新品牌) |
| `skills/add-color.md` | Add a new palette color to an existing brand (在現有品牌中新增一個色板顏色) |
| `skills/add-breakpoint.md` | Add a new breakpoint tier (新增一個斷點級距) |

**Claude Code** — use slash commands: `/validate`, `/add-brand`, `/add-color`, `/add-breakpoint`
// (**Claude Code** — 請使用指令 (slash commands)：`/validate`, `/add-brand`, `/add-color`, `/add-breakpoint`)

**Other tools** — read the corresponding file and follow its steps.
// (**其他工具** — 閱讀相應檔案並遵循其步驟。)
