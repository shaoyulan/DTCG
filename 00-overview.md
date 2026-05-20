# 第 0 章：為什麼前端要在乎 Design Tokens？

> 本教學系列以 **Design Tokens Community Group (DTCG) Specification 2025.10**（2025-10-28 Final Community Group Report）為基底，搭配 **Nuxt 3 + Style Dictionary v5** 生態系示範。
> 每章分為「**基礎篇**」（給所有前端工程師、PM、設計師閱讀）與「**進階篇**」（給設計系統維護者深入鑽研）。
>
> 💡 **想邊讀邊玩？** 每章都有對應的互動版 HTML，本章開 [00-overview.html](00-overview.html)。

---

## 名詞速查表（小白先看這個）

下面這些詞會在後面反覆出現，遇到不熟悉的隨時翻回來：

| 名詞 | 白話解釋 |
|---|---|
| **DTCG** | Design Tokens Community Group — 制定本 SPEC 的 W3C 社群組織。後面也用「DTCG」稱呼這份 SPEC 本身 |
| **SPEC** | Specification 的縮寫，本教學專指 DTCG 2025.10 規格 |
| **token** | 設計決策的最小單位（一個顏色、一個間距、一個陰影） |
| **alias** | 別名引用 — 一顆 token 指向另一顆 token，例：`primary` 指向 `blue-500` |
| **Composite token** | 由多個欄位組成的 token，例：typography 含 fontFamily/fontSize/fontWeight |
| **Group** | tokens.json 裡的巢狀分類，類似命名空間（例：`color → brand → primary`） |
| **CSS variable** | CSS 自訂屬性，寫法 `--color-primary: ...`，用 `var(--color-primary)` 取用 |
| **CSS cascade** | CSS 的「後面覆蓋前面」規則，例：`[data-theme="dark"]` 蓋掉 `:root` 的同名變數 |
| **gamut** | 色域 — 一個色彩空間能表達的所有顏色集合（sRGB 色域 ⊂ Display P3 色域） |
| **OKLCH** | 一種色彩空間，三軸為「亮度 / 飽和度 / 色相」且感知均勻，2026 推薦選用 |
| **preprocessor** | 預處理器 — Style Dictionary 在「正式處理 token 前」先跑一輪轉換的外掛 |
| **permutation** | 排列 / 組合數 — N 個 modifier 各 K 個選項時的笛卡爾積（K^N） |
| **SSR** | Server-Side Rendering，Nuxt 的預設渲染模式（瀏覽器看到的 HTML 是伺服器產的） |
| **Composable** | Vue 3 的 composition API 函式，慣例以 `use` 開頭（例：`useColorMode()`） |

---

## 基礎篇

### 一個常見的故事

設計師在 Figma 把品牌主色從 `#0066ff` 改成 `#0052cc`，於是：

1. 你打開 `tailwind.config.ts`，改 `theme.colors.brand` 一行。
2. 想起 Email 樣板裡也寫死了 `#0066ff`，再改一次。
3. iOS App 那邊有一份自己的 `Colors.swift`，又改一次。
4. 一週後 QA 發現 Storybook 上的某個 Badge 還是舊色，因為它直接寫 `style="background:#0066ff"`。

**問題不是「改色很難」，而是「色值散落在各種方言裡」。** 設計工具、CSS、JS、iOS、Android、Email、Slack message — 每一處都用自己的格式記同一個顏色。

### Design Tokens 是什麼？

把 UI 上「會被多處引用的設計決策」抽出來，存成 **一份跨工具可讀的資料**。最常見的決策包括：

- 顏色（brand primary、background、text 等）
- 字體（family、size、weight、line-height）
- 間距與圓角
- 陰影與動畫曲線

把這些值集中變成「token」，後續所有平台都從同一份來源產生對應檔案。

### DTCG 又是什麼？

在 DTCG 出現之前，每個工具都有自己的 JSON 格式：

| 工具 | 顏色 token 寫法（示意） |
|---|---|
| Style Dictionary v3 | `{ "value": "#0066ff" }` |
| Theo (Salesforce) | `{ "value": "#0066ff", "category": "color" }` |
| Figma Tokens Studio 早期 | `{ "value": "#0066ff", "type": "color" }` |

各家「方言」造成轉換成本高、工具互不相容。**DTCG 是這群人坐下來談出的官方共通格式**，目標是讓 Figma 匯出的 JSON 不用改就能丟給 Style Dictionary，再產出 CSS / iOS / Android 多平台檔案。

### SPEC 三模組地圖

```
┌─────────────────────────────────────────────────────────┐
│  DTCG 2025.10 Specification                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   Format     │  │    Color     │  │   Resolver   │   │
│  │              │  │              │  │              │   │
│  │ JSON 該怎麼   │  │ 顏色 token   │  │ 多主題、多斷  │   │
│  │ 寫、token   │  │ 該用什麼色   │  │ 點、多語境怎  │   │
│  │ 間怎麼引用    │  │ 彩空間表達   │  │ 麼避免值爆炸  │   │
│  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

- **Format**：基底語法。`$value`、`$type`、`$description`、`{alias}` 怎麼寫
- **Color**：顏色特化規範。14 種色彩空間（sRGB、OKLCH、Display P3…）與互轉
- **Resolver**：條件解析。同一份 token 怎麼推導出「light 模式 + 大字體 + B 品牌」這種組合

本系列第 1～3 章依序介紹這三模組，第 4 章把它們組進真實 Nuxt 專案。

### 跑完本系列你會具備的能力

- 看懂 Figma Tokens Studio 匯出的 `tokens.json` 每一個欄位
- 用 Style Dictionary v5 把 `tokens.json` 轉成 CSS variables / TypeScript / Tailwind config
- 在 Nuxt 3 元件裡正確消費 token，並支援 light/dark/品牌切換
- 評估自己團隊適不適合導入 DTCG，導入時優先做哪些事

---

## 進階篇

### DTCG 在 W3C 標準體系的定位

DTCG 2025.10 是 **Final Community Group Report**，**不是** W3C 正式 Recommendation。SPEC 文件自己同時自稱「Candidate Recommendation」 — 但這是 DTCG 內部授予的穩定性標籤，**不是** W3C 標準軌道上的 Candidate Recommendation。差別：

| 類別 | 制定單位 | 法律與穩定性 | 範例 |
|---|---|---|---|
| W3C Recommendation | W3C Working Group | 正式標準、有專利政策保護 | CSS, HTML, WAI-ARIA |
| W3C Working Draft / CR / PR | W3C Working Group | W3C 標準軌道、規格趨於穩定 | 新進中的 CSS 模組 |
| W3C Community Group Report | W3C Community Group | 社群共識、無正式標準效力 | DTCG 各模組 |

**為什麼是 Community Report**：DTCG 想先讓工具與設計團隊跑通實務，再進 W3C 正式流程。截至本教學撰寫時，**W3C 尚未成立 Design Tokens Working Group**，DTCG 仍維持 Community Group 階段，SPEC 文件本身亦明文寫「nor is it on the W3C Standards Track」。是否升級為 Working Group 未公布時程。

### 工具生態現況（2026 Q2）

| 工具 | 角色 | DTCG 2025.10 支援程度 |
|---|---|---|
| **Tokens Studio for Figma** | 來源（設計端產 token） | 高 — 但其 JSON 內仍混合舊式 `type` 與 `$type` |
| **Style Dictionary v5** | 主流 build pipeline | 中 — Format 模組大致對齊，Resolver 模組尚未原生支援 |
| **Terrazzo**（前身 Cobalt） | 原生 DTCG build 工具 | 最高 — 由 SPEC 編輯之一 Drew Powers 主導 |
| **Nuxt UI v3** | 元件庫消費端 | Tailwind v4 + OKLCH，與 Color 模組精神對齊 |
| **Pinceau** | Nuxt 原生 CSS-in-JS | 自有 token schema，可橋接 DTCG |
| **Storybook 8** | 文檔展示 | 透過 addon 顯示 DTCG token |

**現實警示**：SPEC 才剛 Final 半年，**沒有任何工具 100% 支援所有模組**。實務上會：

1. 用 Style Dictionary v5 跑 Format 模組（足夠多數場景）
2. Color 模組挑你瀏覽器支援得到的色彩空間（OKLCH 是甜蜜點）
3. Resolver 模組目前用 Style Dictionary 的 multiple platforms / themes 變通

### 三條學習路徑

依角色推薦不同優先順序：

**前端工程師（消費者）**
```
00 → 04（先看 Nuxt 整合）→ 01（回頭補 Format）→ 02 → 03
```
你的工作主要是消費 token，先看怎麼把 tokens.json 接到 Nuxt 元件最有感。

**設計系統維護者（生產者 + 維護者）**
```
00 → 01 → 02 → 03 → 04
```
按章節順序，把 SPEC 三模組徹底搞清楚再進實戰。

**技術主管（評估導入）**
```
00 進階篇 → 04 進階篇的 CI 章節 → 03 進階篇（permutation 數學）
```
重點看「成本、團隊負擔、長期維護」三件事。

### 為何不直接用 Tailwind / CSS variables 就好？

常見質疑：「我已經用 Tailwind 了，token 寫在 `tailwind.config.ts` 不就好？」

差別在「**跨平台**」與「**跨工具**」：

- 只有 Web：Tailwind 確實夠用
- 有 Email + Web：Tailwind 不能餵 Email，你需要中介格式
- 有 iOS / Android / Web：更需要中介格式
- 多個前端框架（Nuxt + Next + React Native）：中介格式必備

DTCG 的價值是「**單一真相來源 (Single Source of Truth)**」。Tailwind 配置是「Web 的呈現」，DTCG token 是「設計決策本身」。

### 常見誤解先打掉

| 誤解 | 真相 |
|---|---|
| Design Tokens = CSS Variables | CSS Variables 是 token 的**輸出物**之一。Token 可以輸出成 CSS、TS、Swift、XML… |
| 有了 DTCG 就不用 Tailwind | 兩者互補。DTCG 是來源，Tailwind 是消費端 |
| Token 越多越專業 | 過度切分（例如為每個按鈕做專屬 token）會讓系統難維護。先做 base、再做 alias、必要才做 component |
| 改 token 就會破壞所有畫面 | 這正是 token 系統的價值 — 改一處全部生效。若你怕，代表元件還沒收斂到 token |

---

## 下一章預告

[01-format.md](01-format.md)：Format 模組 — tokens.json 該怎麼寫。

從一個三行的最小範例開始，逐步介紹 `$value` / `$type` / Group / Alias / Composite Type，並在進階篇講解 JSON Pointer `$ref` 與 Style Dictionary v5 的落差。

---

## 參考連結

- DTCG 2025.10 總覽：https://www.designtokens.org/tr/2025.10/
- W3C Design Tokens Community Group：https://www.designtokens.org/
- Style Dictionary：https://styledictionary.com/
- Terrazzo：https://terrazzo.app/
