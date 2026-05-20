# 第 3 章：Resolver 模組 —— 一份 Token 跑出所有組合

> 對應 SPEC 章節：[Design Tokens Resolver Module 2025.10](https://www.designtokens.org/tr/2025.10/resolver/)
>
> 本章你會學到：什麼是 sets/modifiers、為什麼它能解決「N 份重複 token」問題、resolution order 與 CSS cascade 的關係，以及如何在 Nuxt 3 + `@nuxtjs/color-mode` 落地。
>
> 💡 **想動手玩？** 互動版有 sets+modifiers playground、permutation 爆炸計算器、build-time vs runtime 對比：[03-resolver.html](03-resolver.html)。

---

## ⚠️ 開始前先看：工具支援度現實

Resolver 模組是 SPEC 三模組中**工具支援度最差的**。截至 2026 Q2：

| 工具 | Resolver 支援 |
|---|---|
| **Style Dictionary v5** | ❌ 完全沒有原生支援 |
| **Terrazzo** | ⚠️ 開發中、部分支援 |
| **Tokens Studio for Figma** | ⚠️ 有自己的 themes 機制，與 SPEC Resolver 並非同一物 |

**這代表**：本章的 `resolver.json` 設定**不能直接餵給上述任何工具跑出多平台輸出**。學完本章後，實務上會：

- **理解觀念**：知道 SPEC 在想什麼、為什麼這樣設計（最大價值）
- **變通方案**：用 SD v5 的多 platform 或自寫 build script 模擬 Resolver 行為（第 3.14 節示範）
- **執行時 cascade**：純 Web 直接用 CSS `[data-theme]` selector 替代（第 3.16 節）

讀本章不要為了「跑出 resolver」，是為了「設計 token 系統時知道該怎麼結構化」。

---

## 基礎篇

### 3.1 問題場景：12 份重複 Token 的噩夢

假設你的產品要支援：

- **2 個主題**：light / dark
- **3 個品牌**：A / B / C
- **2 個字體尺寸偏好**：normal / large

天真做法是寫 **2 × 3 × 2 = 12 份 tokens.json**，每份只差幾個顏色。改一次品牌色要改 4 個檔案，永遠會漏。

Resolver 模組解決的就是這件事：**「只寫一份基底 + 幾份覆蓋規則」**。

### 3.2 兩個核心觀念：sets 與 modifiers

- **sets**：基底 token 檔案們，平鋪堆疊在一起
- **modifiers**：條件覆蓋。每個 modifier 有「條件」與「該套用哪些檔案」

舉個最小範例。檔案結構：

```
tokens/
├── base.tokens.json          ← 共用基底
├── theme/
│   ├── light.tokens.json     ← light 模式覆蓋
│   └── dark.tokens.json      ← dark 模式覆蓋
└── resolver.json             ← Resolver 設定檔
```

`base.tokens.json`：

```json
{
  "color": {
    "brand": { "$value": "#0066ff", "$type": "color" }
  }
}
```

`theme/light.tokens.json`：

```json
{
  "color": {
    "bg": { "$value": "#ffffff", "$type": "color" },
    "text": { "$value": "#171717", "$type": "color" }
  }
}
```

`theme/dark.tokens.json`：

```json
{
  "color": {
    "bg": { "$value": "#0a0a0a", "$type": "color" },
    "text": { "$value": "#fafafa", "$type": "color" }
  }
}
```

`resolver.json`：

```json
{
  "name": "my-tokens",
  "sets": [
    { "name": "base", "values": "./base.tokens.json" }
  ],
  "modifiers": [
    {
      "name": "theme",
      "values": [
        { "name": "light", "values": "./theme/light.tokens.json" },
        { "name": "dark",  "values": "./theme/dark.tokens.json" }
      ]
    }
  ],
  "resolutionOrder": ["base", "theme"]
}
```

讀法：

- `sets` 永遠會被讀
- `modifiers.theme` 是一個「**選擇器**」，下面兩個選項二擇一
- `resolutionOrder` 規定先讀 base、再讓 theme 覆蓋

跑 resolver 時，給它一個 input `{ "theme": "dark" }`，它會回傳：

```json
{
  "color": {
    "brand": { "$value": "#0066ff", "$type": "color" },
    "bg":    { "$value": "#0a0a0a", "$type": "color" },
    "text":  { "$value": "#fafafa", "$type": "color" }
  }
}
```

只有一份輸出，內含 dark 模式的覆蓋結果。

### 3.3 為什麼這比直接寫 12 份檔案好？

| 比較項 | 寫 N 份重複 | sets + modifiers |
|---|---|---|
| 改基底色 | 開 N 個檔案改 | 改 1 個檔案 |
| 加新主題 | 全套複製、改差異 | 新增一個 modifier 檔 |
| token 數量 | N × 100 | 100 + (覆蓋差異) |
| 哪個是「真相」 | 不明 | base 是真相，其餘是 patch |

### 3.4 Nuxt 落地：對應到 `@nuxtjs/color-mode`

Resolver 在「設計時」幫你管理組合。**執行時**呢？通常會 build 出多份 CSS，每份對應一個組合，再用 selector 切換。

```bash
# 用 resolver build 出兩份 CSS
tokens-build --theme=light → assets/css/theme-light.css
tokens-build --theme=dark  → assets/css/theme-dark.css
```

兩份 CSS 結構：

```css
/* theme-light.css */
[data-theme="light"] {
  --color-bg: #ffffff;
  --color-text: #171717;
}

/* theme-dark.css */
[data-theme="dark"] {
  --color-bg: #0a0a0a;
  --color-text: #fafafa;
}
```

裝 `@nuxtjs/color-mode`：

```bash
pnpm add -D @nuxtjs/color-mode
```

`nuxt.config.ts`：

```ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/color-mode'],
  colorMode: {
    classSuffix: '',           // 用 `light` 而不是 `light-mode`
    dataValue: 'theme',        // 套用 [data-theme="..."]
    preference: 'system',
    fallback: 'light'
  },
  css: [
    '~/assets/css/theme-light.css',
    '~/assets/css/theme-dark.css'
  ]
});
```

元件裡：

```vue
<template>
  <button class="cta" @click="toggle">切換主題（目前：{{ $colorMode.value }}）</button>
</template>

<script setup>
const colorMode = useColorMode();
function toggle() {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark';
}
</script>

<style scoped>
.cta {
  background: var(--color-brand);   /* 來自 base，永遠不變 */
  color: var(--color-text);         /* 來自 theme，隨切換變 */
}
</style>
```

完成了 — 一份基底、兩份主題覆蓋、CSS variable 自動跟著 HTML 屬性切換。

### 3.5 最常見的延伸：加上 density

加一個 modifier，控制元件密度（compact / normal / spacious）：

```json
{
  "modifiers": [
    {
      "name": "theme",
      "values": [
        { "name": "light", "values": "./theme/light.tokens.json" },
        { "name": "dark",  "values": "./theme/dark.tokens.json" }
      ]
    },
    {
      "name": "density",
      "values": [
        { "name": "compact",  "values": "./density/compact.tokens.json" },
        { "name": "normal",   "values": "./density/normal.tokens.json" },
        { "name": "spacious", "values": "./density/spacious.tokens.json" }
      ]
    }
  ],
  "resolutionOrder": ["base", "theme", "density"]
}
```

組合數：2 (theme) × 3 (density) = 6 份輸出。但你還是只維護 6 個小檔案（差異），不是 6 份完整 token 檔。

---

## 進階篇

### 3.6 Orthogonality 與 Permutation

SPEC 2.1/2.2 定義：

- **Orthogonality（正交性）**：modifiers 彼此獨立。theme 跟 density 互不影響，任意組合都成立
- **Permutation（排列）**：所有 modifier 的笛卡爾積。N 個 modifier 每個 K 選項 → K^N 個組合

**陷阱**：modifier 越多，組合爆炸越快。3 個 modifier 各 4 選 = 64 種。

**控制策略**：

1. **問自己每個 modifier 是否真的正交**：「品牌 A 的 dark 模式」跟「品牌 B 的 dark 模式」如果只差幾顆顏色，可能應該合併
2. **只 build 你真的會用到的組合**，不要每個 permutation 都產
3. **同層 modifier 用 `oneOf`**（如果工具支援）：例如 brand 只能擇一，不是疊加

### 3.7 Resolution Logic：四階段

SPEC 6.x 明確規範解析流程：

```
1. Input validation
   ├─ 檢查 modifier 名稱、值是否合法
   ├─ 大小寫處理（SPEC §5.1 建議實作採用 case-insensitive，但非設定鍵）
   └─ 必填 modifier 缺少就報錯

2. Ordering
   └─ 依 resolutionOrder 排出檔案讀取順序

3. Aliases 解析
   ├─ {token.path} 展開
   └─ $ref 解析（若工具支援）

4. Resolution（合併）
   ├─ 後讀的覆蓋先讀的
   └─ "Last occurrence wins"（= CSS cascade）
```

第 4 步是關鍵：**Last Occurrence Wins**。如果 base 與 theme/dark 都定義了 `color.bg`，theme/dark 贏。這跟 CSS 的「後面 selector 蓋掉前面」一致。

### 3.8 完整 Resolver 設定檔結構

```json
{
  "$schema": "https://design-tokens.github.io/resolver/schema.json",
  "name": "acme-design-tokens",
  "version": "1.0.0",
  "description": "ACME 公司設計 token 解析配置",

  "sets": [
    { "name": "primitive", "values": "./tokens/primitive.tokens.json" },
    { "name": "semantic",  "values": "./tokens/semantic.tokens.json" }
  ],

  "modifiers": [
    {
      "name": "theme",
      "description": "亮暗模式",
      "values": [
        { "name": "light", "values": "./themes/light.tokens.json" },
        { "name": "dark",  "values": "./themes/dark.tokens.json" }
      ]
    },
    {
      "name": "brand",
      "description": "品牌切換",
      "values": [
        { "name": "acme",   "values": "./brands/acme.tokens.json" },
        { "name": "subbrand","values": "./brands/subbrand.tokens.json" }
      ]
    }
  ],

  "resolutionOrder": ["primitive", "semantic", "theme", "brand"],

  "$extensions": {
    "com.mycompany.docs": { "exampleConfig": { "theme": "light", "brand": "acme" } }
  }
}
```

### 3.9 Reference Objects 與 `$ref`

Resolver 模組裡 `values` 不一定是檔案路徑字串，可以是 reference object：

```json
{
  "sets": [
    { "name": "primitive", "values": { "$ref": "./tokens/primitive.tokens.json" } }
  ]
}
```

字串等同於 `{ "$ref": "..." }`。**為什麼要 reference object？** 因為可以加額外屬性（如 conditional loading，未來擴充）。

### 3.10 `$defs`：reusable definitions

可以把重複的 modifier 結構抽出來：

```json
{
  "$defs": {
    "themeModifier": {
      "name": "theme",
      "values": [
        { "name": "light", "values": "./light.tokens.json" },
        { "name": "dark",  "values": "./dark.tokens.json" }
      ]
    }
  },
  "modifiers": [
    { "$ref": "#/$defs/themeModifier" }
  ]
}
```

實務上設計系統小時用不到，多檔 monorepo 才有感。

> ⚠️ **SPEC §7.2 警告**：規格文件明文標示「Using `$defs` for files」的行為是 **undefined behavior**，不同工具實作可能不一致。本節示範語法供你理解概念，**不建議在 production 倚賴此功能**。等 SPEC 後續版本明確定義行為再用比較安全。

### 3.11 Bundling：把整套 tokens 打成一檔

實戰常見場景：把所有 sets/modifiers 跟 base 一起 inline 成一個獨立的 resolved JSON，方便發布或快取。

**SPEC 7.1 Inlining files**：build 工具把所有外部檔案內容讀進來、塞進主檔，產出單一自含檔。

**SPEC 7.2 Using $defs for files**：用 `$defs` 把多檔結構保留，但放在同一檔內。

實務：你會看到兩種建構產物：

| 形式 | 用途 |
|---|---|
| Resolved（已解析）單一 JSON | 給消費端工具（如 Tailwind 讀） |
| Bundled（多檔結構保留） | 給 token CDN 或 design system 文檔 |

### 3.12 Inputs 細節

`inputs` 是你呼叫 resolver 時餵的「條件」：

```json
{ "theme": "dark", "brand": "acme" }
```

**大小寫敏感性**（SPEC 5.1）：SPEC 建議實作 **應該（SHOULD）** 採用大小寫不敏感比對 — 但**這只是規格的建議性文字、不是一個可設定的欄位**。具體實作（你的 build script、Terrazzo 等）會自己決定如何遵循這個建議。

> 早期版本的本教學曾寫「可以在 resolver 設定改 `caseSensitive: false`」 — 這是錯的，SPEC 並未定義這樣的設定鍵。請以本段為準。

**enforcing strings**（SPEC 5.2）：所有 input 值必須是字串，不能是布林或數字。`{ "darkMode": true }` 不合法，要寫 `{ "theme": "dark" }`。

### 3.13 工具現況：Resolver 還沒有官方實作

**重要警示**：Resolver 模組是 SPEC 三模組裡**工具支援最弱**的：

| 工具 | Resolver 支援 |
|---|---|
| Style Dictionary v5 | ❌ 完全沒有原生支援 |
| Terrazzo | ⚠️ 開發中，部分支援 |
| Tokens Studio for Figma | ⚠️ 有自己的 themes 機制，與 SPEC 不完全對齊 |

**這代表**：2026 Q2 想用 Resolver，得自己寫 build 邏輯，或用變通方案。

### 3.14 Style Dictionary v5 變通方案

用 SD v5 多 platform 模擬 Resolver：

```js
// style-dictionary.config.mjs
import StyleDictionary from 'style-dictionary';
import { register } from '@tokens-studio/sd-transforms';

register(StyleDictionary);

const themes = ['light', 'dark'];
const brands = ['acme', 'subbrand'];

for (const theme of themes) {
  for (const brand of brands) {
    const sd = new StyleDictionary({
      source: [
        'tokens/primitive.tokens.json',
        'tokens/semantic.tokens.json',
        `tokens/themes/${theme}.tokens.json`,
        `tokens/brands/${brand}.tokens.json`
      ],
      preprocessors: ['tokens-studio'],
      platforms: {
        css: {
          transformGroup: 'css',
          buildPath: `assets/css/`,
          files: [{
            destination: `theme-${theme}-${brand}.css`,
            format: 'css/variables',
            options: {
              selector: `[data-theme="${theme}"][data-brand="${brand}"]`
            }
          }]
        }
      }
    });
    await sd.buildAllPlatforms();
  }
}
```

這個方案會產出：

```
theme-light-acme.css
theme-light-subbrand.css
theme-dark-acme.css
theme-dark-subbrand.css
```

每份 CSS 用不同 selector 範圍。HTML 切換：

```html
<html data-theme="dark" data-brand="acme">
```

CSS variable 就會走對應那份。

**缺點**：

- 不是真正的 Resolver — 是「**先展開所有 permutation 再 build**」
- 8 個 modifier × 各 3 選 = 6561 份 CSS（爆炸）
- 但對 2–3 個 modifier 的中小型系統夠用

### 3.15 自寫 Resolver 的關鍵 50 行（觀念示意）

```js
// resolve.js
import fs from 'node:fs';

function loadTokens(path) {
  return JSON.parse(fs.readFileSync(path, 'utf8'));
}

function deepMerge(a, b) {
  if (typeof b !== 'object' || b === null) return b;
  if (typeof a !== 'object' || a === null) return b;
  // SPEC 規定 array（例如 shadow 的多層陰影）是整顆覆蓋而非合併
  if (Array.isArray(b)) return b;
  const result = { ...a };
  for (const key of Object.keys(b)) {
    result[key] = deepMerge(a[key], b[key]);
  }
  return result;
}

export function resolve(resolverConfig, inputs) {
  // 1. Input validation
  for (const modifier of resolverConfig.modifiers) {
    const inputValue = inputs[modifier.name];
    const allowed = modifier.values.map(v => v.name);
    if (!allowed.includes(inputValue)) {
      throw new Error(`Invalid input ${modifier.name}=${inputValue}`);
    }
  }

  // 2. Ordering：依 resolutionOrder 取對應檔案
  const orderedFiles = [];
  for (const name of resolverConfig.resolutionOrder) {
    const setMatch = resolverConfig.sets.find(s => s.name === name);
    if (setMatch) {
      orderedFiles.push(setMatch.values);
      continue;
    }
    const modMatch = resolverConfig.modifiers.find(m => m.name === name);
    if (modMatch) {
      const valueMatch = modMatch.values.find(v => v.name === inputs[name]);
      orderedFiles.push(valueMatch.values);
    }
  }

  // 3 & 4. 讀取與合併（Last occurrence wins）
  let result = {};
  for (const filePath of orderedFiles) {
    result = deepMerge(result, loadTokens(filePath));
  }

  return result;
}

// 用法
const config = JSON.parse(fs.readFileSync('resolver.json'));
const resolved = resolve(config, { theme: 'dark', brand: 'acme' });
console.log(resolved);
```

實戰你還需要：

- Alias 解析（找 `{...}` 字串並展開）
- Glob 路徑支援
- 錯誤訊息友善化
- 跟 Style Dictionary 整合（產出 platform 檔）

### 3.16 CSS Cascade 才是執行時的真 Resolver

冷知識：你**不一定要**在 build 時 resolve 所有組合。CSS variable 本身就是 cascade 系統，可以這樣寫：

```css
/* 基底 */
:root {
  --color-bg: #ffffff;
  --color-text: #171717;
}

/* dark 覆蓋 */
[data-theme="dark"] {
  --color-bg: #0a0a0a;
  --color-text: #fafafa;
}

/* brand 覆蓋 */
[data-brand="subbrand"] {
  --color-brand: #ff6b00;
}
```

當 HTML 是 `<html data-theme="dark" data-brand="subbrand">`，瀏覽器自動 cascade 合併。**這就是 Resolver 的 last occurrence wins 在執行時的版本**。

**何時 build-time resolve、何時 runtime cascade**：

| 策略 | 適用 |
|---|---|
| Build-time（resolver） | 主題很多但平台多元（要產 iOS/Android）、需嚴格驗證每個組合 |
| Runtime cascade（CSS） | 純 Web、組合不多、要動態切換無 flash |

---

## 練習題

1. 為一個 Nuxt 專案設定 light/dark 兩個 theme modifier，用 `@nuxtjs/color-mode` 切換並驗證
2. 加入第三個 modifier「density」（compact/normal），用 CSS cascade 方式實作（不要 build-time resolve）
3. **進階**：寫一支 Node script 讀 resolver.json，輸入 `{theme: "dark", brand: "acme"}`，輸出 resolved tokens.json
4. **進階**：算一算你目前產品如果有 3 個 theme × 4 個品牌 × 2 個密度 = 24 個 permutation，CSS 檔案爆炸怎麼解？評估 build-time 與 runtime 兩種方案

---

## 下一章預告

[04-nuxt-integration.md](04-nuxt-integration.md)：Nuxt 實戰整合 — 從 tokens.json 到 `.vue` 元件的端到端管線。

我們會從零打造一個 Nuxt 3 + Style Dictionary v5 + Tailwind v4 的完整工程，包含 TypeScript 型別、Storybook 文檔頁、CI 自動 build、Figma Tokens Studio 同步流程。
