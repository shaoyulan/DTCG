# 第 4 章：Nuxt 實戰整合 —— 從 tokens.json 到 .vue

> 本章你會學到：在通用 Nuxt 3 專案打造 DTCG → Style Dictionary v5 → CSS variables → Tailwind v4 → Vue 元件的完整管線，並補上 TypeScript 型別、Storybook 文檔、CI 自動化、與 Figma Tokens Studio 同步流程。
>
> 💡 **想動手玩？** 互動版有管線視覺化、Live theme/brand 切換、專案結構互動樹：[04-nuxt-integration.html](04-nuxt-integration.html)。

---

## ⚠️ 前置確認：本章的小白門檻

本章是「實戰章」，**比前三章假設更多前置知識**。在動手前確認你具備：

| 需要會的事 | 不會的話怎麼辦 |
|---|---|
| 能用 `nuxi init` 起一個 Nuxt 3 hello world 並 `pnpm dev` 跑起來 | 先看 [Nuxt 官方 Getting Started](https://nuxt.com/docs/getting-started/installation) |
| 看得懂 `<script setup>`、`ref()`、`computed()` 等 Vue 3 Composition API | 看 [Vue 3 Composition API 入門](https://vuejs.org/guide/introduction.html) |
| 用過 Tailwind CSS（任何版本） | 看 [Tailwind 入門](https://tailwindcss.com/docs/installation) |
| 用過 `pnpm` 或至少 `npm` | 兩者指令類似，本章用 `pnpm` 但都可替換 |

### Vue 3 速覽（給只用過 Options API 的讀者）

本章會反覆出現的 Vue 3 寫法：

```vue
<script setup>
// "Composition API + <script setup>" 是 Vue 3 推薦寫法
// 不用寫 export default、不用 return — 變數自動暴露給 template

import { ref, computed } from 'vue';
const count = ref(0);                    // 響應式變數
const double = computed(() => count.value * 2);
function inc() { count.value++ }
</script>

<template>
  <button @click="inc">{{ count }} / {{ double }}</button>
</template>
```

```ts
// "Composable" 是把可重用 reactive 邏輯抽成函式，慣例以 use 開頭
function useColorMode() { /* ... */ }
// 在元件用：
const colorMode = useColorMode();
```

**Nuxt 特有概念**：

- `~/` 與 `@/`：Nuxt 內建路徑 alias，指向專案根目錄（例：`~/assets/css/main.css`）
- `nuxt.config.ts` 的 `modules: [...]`：Nuxt 模組系統，幫你裝 plugin（例：`@nuxtjs/color-mode`）
- `app.config.ts`：執行時可讀的設定檔
- 自動 import：composables/、components/ 內的東西不用寫 import

如果這些觀念對你陌生，**強烈建議先完成 Nuxt 官方 tutorial 再回來看本章**，否則會卡很多細節。

---

## 基礎篇

### 4.1 完整專案結構

```
my-nuxt-app/
├── tokens/                          ← Token 原始來源（手寫或 Figma 匯出）
│   ├── primitive.tokens.json        ← Base 層：純色、純尺寸
│   ├── semantic.tokens.json         ← Alias 層：primary、surface、text
│   └── themes/
│       ├── light.tokens.json
│       └── dark.tokens.json
├── build/                           ← Style Dictionary 產物（gitignore）
│   ├── tokens.d.ts
│   └── tokens.json (resolved)
├── assets/css/
│   ├── tokens-base.css              ← Style Dictionary 輸出
│   ├── tokens-light.css
│   ├── tokens-dark.css
│   └── main.css                     ← @import "tailwindcss"
├── style-dictionary.config.mjs
├── nuxt.config.ts
└── package.json
```

### 4.2 從零開始：建立 Nuxt 專案

```bash
pnpm dlx nuxi@latest init my-nuxt-app
cd my-nuxt-app
pnpm install
```

加裝套件：

```bash
pnpm add -D style-dictionary @tokens-studio/sd-transforms tailwindcss @nuxtjs/color-mode @tailwindcss/vite
```

各套件用途：

| 套件 | 用途 |
|---|---|
| `style-dictionary` | 把 tokens.json 轉成 CSS / TS 等多平台檔 |
| `@tokens-studio/sd-transforms` | 註冊 `tokens-studio` preprocessor，讓 SD v5 順利讀 DTCG 格式（特別是混合舊欄位的 Tokens Studio 匯出檔） |
| `tailwindcss` + `@tailwindcss/vite` | Tailwind v4 + Vite 插件 |
| `@nuxtjs/color-mode` | Nuxt 的 light/dark 主題切換模組 |

### 4.3 寫第一份 token

`tokens/primitive.tokens.json`：

```json
{
  "color": {
    "$type": "color",
    "blue": {
      "50":  { "$value": "oklch(0.97 0.02 264)" },
      "500": { "$value": "oklch(0.55 0.22 264)" },
      "900": { "$value": "oklch(0.20 0.10 264)" }
    },
    "neutral": {
      "0":   { "$value": "oklch(1.00 0 0)" },
      "50":  { "$value": "oklch(0.97 0 0)" },
      "900": { "$value": "oklch(0.20 0 0)" },
      "1000":{ "$value": "oklch(0.00 0 0)" }
    }
  },
  "dimension": {
    "$type": "dimension",
    "spacing": {
      "xs": { "$value": "4px" },
      "sm": { "$value": "8px" },
      "md": { "$value": "16px" },
      "lg": { "$value": "24px" }
    }
  }
}
```

`tokens/semantic.tokens.json`：

```json
{
  "color": {
    "$type": "color",
    "primary": { "$value": "{color.blue.500}" },
    "primary-hover": { "$value": "{color.blue.900}" }
  }
}
```

`tokens/themes/light.tokens.json`：

```json
{
  "color": {
    "$type": "color",
    "bg":      { "$value": "{color.neutral.0}" },
    "text":    { "$value": "{color.neutral.900}" },
    "surface": { "$value": "{color.neutral.50}" }
  }
}
```

`tokens/themes/dark.tokens.json`：

```json
{
  "color": {
    "$type": "color",
    "bg":      { "$value": "{color.neutral.1000}" },
    "text":    { "$value": "{color.neutral.50}" },
    "surface": { "$value": "{color.neutral.900}" }
  }
}
```

### 4.4 設定 Style Dictionary v5

`style-dictionary.config.mjs`：

```js
import StyleDictionary from 'style-dictionary';
import { register } from '@tokens-studio/sd-transforms';

// 必須在使用 'tokens-studio' preprocessor 之前呼叫一次
register(StyleDictionary);

const themes = ['light', 'dark'];

// 共用 base 與 semantic
const base = {
  source: [
    'tokens/primitive.tokens.json',
    'tokens/semantic.tokens.json'
  ],
  preprocessors: ['tokens-studio'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'assets/css/',
      files: [{
        destination: 'tokens-base.css',
        format: 'css/variables',
        options: { selector: ':root' }
      }]
    }
  }
};

// 每個 theme 單獨 build
const perTheme = (theme) => ({
  source: [
    'tokens/primitive.tokens.json',
    'tokens/semantic.tokens.json',
    `tokens/themes/${theme}.tokens.json`
  ],
  preprocessors: ['tokens-studio'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'assets/css/',
      files: [{
        destination: `tokens-${theme}.css`,
        format: 'css/variables',
        // 只輸出 themes/{theme} 那一檔貢獻的 token
        // ⚠️ 注意：若 themes/{theme} 引用 base 的 alias（如 {color.neutral.0}），
        //   alias 會被 SD 解析為實際值再輸出，不會出現懸空 var()
        filter: (token) => token.filePath.includes(`themes/${theme}`),
        options: { selector: `[data-theme="${theme}"]`, outputReferences: false }
      }]
    }
  }
});

async function build() {
  await new StyleDictionary(base).buildAllPlatforms();
  for (const t of themes) {
    await new StyleDictionary(perTheme(t)).buildAllPlatforms();
  }
}

build();
```

> **`outputReferences: false` 的重要性**：theme 檔案內 `{color.neutral.0}` 這類 alias 需要解析為實際值（如 `oklch(1 0 0)`）才能寫進 CSS，因為 theme 輸出檔被 filter 過，CSS 變數 `--color-neutral-0` 可能不存在於同一個 selector 範圍。設 `false` 避免 `var(--color-neutral-0)` 找不到變數的問題。

`package.json` 加 script：

```json
{
  "scripts": {
    "tokens:build": "node style-dictionary.config.mjs",
    "dev": "pnpm tokens:build && nuxt dev"
  }
}
```

跑：

```bash
pnpm tokens:build
```

產出三個檔案（**加了 prefix 之後**的長相，配合 4.5 節的命名隔離設計）：

```css
/* assets/css/tokens-base.css */
:root {
  --token-color-blue-500: oklch(0.55 0.22 264);
  --token-color-neutral-0: oklch(1.00 0 0);
  --token-color-primary: oklch(0.55 0.22 264);  /* alias 已解析 */
  /* ... */
}

/* assets/css/tokens-light.css */
[data-theme="light"] {
  --token-color-bg: oklch(1.00 0 0);
  --token-color-text: oklch(0.20 0 0);
  --token-color-surface: oklch(0.97 0 0);
}

/* assets/css/tokens-dark.css */
[data-theme="dark"] {
  --token-color-bg: oklch(0.00 0 0);
  --token-color-text: oklch(0.97 0 0);
  --token-color-surface: oklch(0.20 0 0);
}
```

### 4.5 設定 Nuxt 與 Tailwind v4

⚠️ **這一節是初學者最容易踩錯的地方**：Tailwind v4 的 `@theme` 區塊內若把 `--color-primary` 設成 `var(--color-primary)`，會構成「**自我引用**」、CSS 變數最終解析為空值，整個 Tailwind utility（例如 `.bg-primary`）會壞掉。

**正確做法是兩層命名隔離**：

1. SD 輸出的 CSS 變數加前綴 `--token-*`（代表「原始 token」）
2. Tailwind `@theme` 內的變數另一層命名 `--color-*`（代表「Tailwind 認的色彩 token」），其值參照 `--token-*`

實作：

**修改 SD config** — 讓輸出帶前綴。在 `style-dictionary.config.mjs` 的 platform 設定加 `options.prefix`：

```js
platforms: {
  css: {
    transformGroup: 'css',
    prefix: 'token',           // 變數名前加 --token-
    buildPath: 'assets/css/',
    files: [/* ... */]
  }
}
```

如此 SD 會輸出 `--token-color-primary: oklch(...)` 而非 `--color-primary`。

**寫 `assets/css/main.css`**：

```css
@import "tailwindcss";

@theme {
  /* Tailwind utility (bg-primary, text-text) 用的變數名 */
  /* 值參照 SD 輸出的 --token-* 變數，不會自我引用 */
  --color-primary:       var(--token-color-primary);
  --color-primary-hover: var(--token-color-primary-hover);
  --color-bg:            var(--token-color-bg);
  --color-text:          var(--token-color-text);
  --color-surface:       var(--token-color-surface);
}
```

**替代簡化方案**（不用 prefix）：直接在 `@theme` 寫死字面值：

```css
@theme {
  --color-primary: oklch(0.55 0.22 264);
  --color-bg:      light-dark(oklch(1 0 0), oklch(0.15 0 0));
}
```

但這樣失去「SD → CSS 自動同步」的好處。本教學以 prefix 方案為主。

`nuxt.config.ts`：

```ts
import tailwindcss from '@tailwindcss/vite';

export default defineNuxtConfig({
  modules: ['@nuxtjs/color-mode'],
  colorMode: {
    classSuffix: '',
    dataValue: 'theme',
    preference: 'system',
    fallback: 'light'
  },
  css: [
    '~/assets/css/tokens-base.css',
    '~/assets/css/tokens-light.css',
    '~/assets/css/tokens-dark.css',
    '~/assets/css/main.css'
  ],
  vite: {
    plugins: [tailwindcss()]
  }
});
```

### 4.6 第一個元件

`components/Button.vue`：

```vue
<template>
  <button class="px-4 py-2 rounded-md transition-colors bg-primary hover:bg-primary-hover text-white">
    <slot />
  </button>
</template>
```

`app.vue`：

```vue
<template>
  <div class="min-h-screen bg-bg text-text">
    <header class="p-4 flex justify-between items-center">
      <h1 class="text-2xl font-bold">Design Tokens 示範</h1>
      <button @click="toggle" class="px-3 py-1 bg-surface rounded">
        {{ colorMode.value === 'dark' ? '☀️ Light' : '🌙 Dark' }}
      </button>
    </header>
    <main class="p-4">
      <Button>主要按鈕</Button>
    </main>
  </div>
</template>

<script setup>
const colorMode = useColorMode();
function toggle() {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark';
}
</script>
```

`pnpm dev` 跑起來，切換按鈕會看到整頁主題切換。

到這裡，DTCG token → Style Dictionary → CSS variables → Tailwind → Vue 元件 的完整管線已經跑通。

---

## 進階篇

### 4.7 TypeScript 型別安全

讓 token 名稱有自動補全。為 Style Dictionary 增加一個 `js` 平台輸出 `.ts`：

`style-dictionary.config.mjs` 修改：

```js
const base = {
  source: ['tokens/primitive.tokens.json', 'tokens/semantic.tokens.json'],
  preprocessors: ['tokens-studio'],
  platforms: {
    css: { /* ... 同上 */ },
    ts: {
      transformGroup: 'js',
      buildPath: 'build/',
      files: [{
        destination: 'tokens.ts',
        format: 'javascript/esm'
      }]
    },
    dts: {
      transformGroup: 'js',
      buildPath: 'build/',
      files: [{
        destination: 'tokens.d.ts',
        format: 'typescript/es6-declarations'
      }]
    }
  }
};
```

產出 `build/tokens.ts`：

```ts
export const colorBlue500 = "oklch(0.55 0.22 264)";
export const colorPrimary = "oklch(0.55 0.22 264)";
export const dimensionSpacingMd = "16px";
// ...
```

Composables 包一層：

```ts
// composables/useTokens.ts
import * as tokens from '~/build/tokens';
export const useTokens = () => tokens;
```

元件中：

```vue
<script setup>
const tokens = useTokens();
// tokens.colorPrimary 有完整自動補全
</script>
```

### 4.8 在 `<script setup>` 用 v-bind() 注入 token

> **`v-bind()` 是什麼？** 這是 Vue 3 SFC 的特性 — 讓 `<style>` 內的 CSS 可以引用 `<script setup>` 內的響應式變數。Vue 編譯時會把 `v-bind(accent)` 替換成一個自動產生的 CSS variable（如 `var(--xxx)`），並在 component mount 時把實際值塞進去。這不是 CSS 標準，是 Vue 編譯期幫你做的事。

不一定每次都得寫 CSS variable，可以在元件內動態決定：

```vue
<template>
  <div class="card">動態色卡</div>
</template>

<script setup>
import { ref } from 'vue';
const accent = ref('oklch(0.7 0.2 30)');
</script>

<style scoped>
.card {
  background: v-bind(accent);
  padding: 1rem;
  border-radius: 8px;
}
</style>
```

注意：`v-bind()` 在 build time 轉成 CSS variable，所以仍然走 cascade 系統，不損失效能。**只在「真的需要 reactive」時用，多數情況直接 `var(--color-primary)` 更簡單**。

### 4.9 Pinceau 路線：原生 Nuxt token 系統

[Pinceau](https://pinceau.dev/) 是 Nuxt 生態的 CSS-in-JS + token 系統，與 DTCG 不完全等價但精神接近。優劣：

| 比較項 | Style Dictionary + CSS Variables | Pinceau |
|---|---|---|
| 工具成熟度 | 高，業界標準 | 中，Nuxt 圈內知名 |
| DTCG 對齊 | 透過 preprocessor | 自有 schema |
| 型別安全 | 需自行配置 | 內建 |
| Runtime cost | 0（純 CSS） | 小（CSS-in-JS） |
| 多框架可攜 | ✅（CSS 通用） | ❌（只給 Vue） |

**建議**：純 Nuxt 專案、又重型別 → Pinceau。跨框架 / 跨平台 → Style Dictionary。

### 4.10 Storybook 文檔頁：自動列出 Token

裝 Storybook 與 design-token addon：

```bash
pnpm dlx storybook@latest init
pnpm add -D @storybook/addon-designs storybook-design-token
```

`.storybook/main.ts`：

```ts
export default {
  addons: ['storybook-design-token']
};
```

新增一個 token preview story：

```ts
// stories/Tokens.stories.ts
import type { Meta, StoryObj } from '@storybook/vue3';

const meta: Meta = {
  title: 'Design Tokens/Colors'
};
export default meta;

export const Palette: StoryObj = {
  render: () => ({
    template: `
      <div class="grid grid-cols-4 gap-4">
        <div v-for="token in tokens" :key="token.name" class="space-y-2">
          <div :style="{ background: token.value, height: '64px', borderRadius: '8px' }" />
          <p class="text-xs">{{ token.name }}</p>
          <p class="text-xs text-gray-500">{{ token.value }}</p>
        </div>
      </div>
    `,
    setup() {
      return {
        tokens: [
          { name: 'primary', value: 'var(--color-primary)' },
          { name: 'surface', value: 'var(--color-surface)' },
          { name: 'text', value: 'var(--color-text)' }
        ]
      };
    }
  })
};
```

更高階做法：寫一個 script 讀 `build/tokens.json`，自動產 Storybook story。

### 4.11 寫死色值的防呆機制：stylelint（不是 ESLint）

⚠️ **不要用 ESLint 檢查 CSS / `<style>` 區塊**：ESLint 主要掃 JavaScript AST，**不會解析 `.vue` 的 `<style>` 也不會解析 `.css` 檔**，即使設定 `files: ['**/*.css']` 也只是讓 ESLint「嘗試把 CSS 當 JS 解析」，結果通常不會如預期。**寫死色值的偵測應該交給 stylelint**。

裝 stylelint：

```bash
pnpm add -D stylelint stylelint-config-recommended stylelint-config-recommended-vue
```

`.stylelintrc.json`：

```json
{
  "extends": [
    "stylelint-config-recommended",
    "stylelint-config-recommended-vue"
  ],
  "rules": {
    "color-no-hex": [true, {
      "message": "請用 CSS variable (例 var(--color-primary))，不要寫死 hex 色值"
    }],
    "color-named": ["never", {
      "message": "請用 CSS variable，不要用 named color (例 'red')"
    }]
  }
}
```

跑：

```bash
pnpm stylelint "**/*.{css,vue}"
```

**進階**：寫 stylelint custom rule，讀 `build/tokens.json` 並檢查 `var(--color-xxx)` 是否真的存在於已知 token 清單，避免拼錯 variable 名。

### 4.12 CI 整合

`.github/workflows/tokens.yml`：

```yaml
name: Token Build

on:
  pull_request:
    paths:
      - 'tokens/**'
      - 'style-dictionary.config.mjs'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # ⚠️ 順序重要：pnpm/action-setup 要在 setup-node 之前，否則 cache: 'pnpm' 會找不到 pnpm
      - uses: pnpm/action-setup@v3
        with:
          version: 9
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm tokens:build

      # 檢查 build 後 CSS 沒有變動（代表 tokens.json 改動已 commit 對應 build 產物）
      - name: Detect uncommitted token build artifacts
        run: |
          if [[ -n "$(git status --porcelain assets/css/)" ]]; then
            echo "❌ Token build 後檔案有差異，請執行 pnpm tokens:build 並 commit"
            git diff
            exit 1
          fi

      # Visual regression（可選）
      - run: pnpm storybook:build
      - uses: chromaui/action@v1
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

### 4.13 Figma Tokens Studio 同步流程

完整 GitOps：

```
[ Figma 設計師 ]
     │ 在 Tokens Studio 改 token
     ▼
[ Tokens Studio plugin ]
     │ Push to GitHub（直接 commit 或開 PR）
     ▼
[ GitHub: tokens/ 目錄更新 ]
     │ CI 觸發
     ▼
[ Style Dictionary build ]
     │ 輸出 assets/css/*.css 與 build/tokens.ts
     ▼
[ Nuxt build & deploy ]
     │
     ▼
[ 上線 ]
```

**Tokens Studio 設定**：

1. Tokens Studio 介面開 Sync → GitHub
2. 填 repo 與 branch，授權
3. 推送選 "Pull request" 模式（不要直推 main）
4. PR 上 CI 自動 build，merge 後上線

**注意事項**：

- Tokens Studio 預設用 **舊 DTCG 格式**（`type` 而非 `$type`）。在設定裡開 "Use DTCG format" 才會用 `$type`
- Tokens Studio 的「Themes」與 SPEC Resolver 不完全一致，先用單一主題簡單版本，需要多主題時再評估是否切到 Resolver

### 4.14 處理 SPEC 與 Tokens Studio 的格式落差

Tokens Studio 匯出可能有舊欄位（`type`、`value` 沒加 `$`）。寫一個 preprocessor 統一：

```js
// scripts/normalize-tokens.mjs
import fs from 'node:fs';
import { glob } from 'glob';

function normalize(node) {
  if (typeof node !== 'object' || node === null) return node;
  if ('value' in node && !('$value' in node)) {
    node.$value = node.value;
    delete node.value;
  }
  if ('type' in node && !('$type' in node)) {
    node.$type = node.type;
    delete node.type;
  }
  for (const key of Object.keys(node)) {
    if (!key.startsWith('$')) node[key] = normalize(node[key]);
  }
  return node;
}

const files = await glob('tokens/**/*.json');
for (const file of files) {
  const data = JSON.parse(fs.readFileSync(file, 'utf8'));
  fs.writeFileSync(file, JSON.stringify(normalize(data), null, 2));
}
```

加進 `package.json`：

```json
{
  "scripts": {
    "tokens:normalize": "node scripts/normalize-tokens.mjs",
    "tokens:build": "pnpm tokens:normalize && node style-dictionary.config.mjs"
  }
}
```

### 4.15 多 Nuxt 專案共用 Token 套件

Monorepo / 多前端時，把 token 抽成 npm 套件：

```
@acme/design-tokens/
├── tokens/                    ← 原始檔
├── dist/
│   ├── css/                   ← build 後 CSS
│   ├── js/                    ← build 後 TS/JS
│   └── tokens.json            ← resolved JSON
├── package.json
└── style-dictionary.config.mjs
```

`package.json`：

```json
{
  "name": "@acme/design-tokens",
  "exports": {
    "./css": "./dist/css/tokens.css",
    "./js": "./dist/js/tokens.js",
    "./types": "./dist/js/tokens.d.ts",
    "./raw": "./dist/tokens.json"
  }
}
```

Nuxt 端：

```ts
// nuxt.config.ts
import '@acme/design-tokens/css';

export default defineNuxtConfig({ /* ... */ });
```

### 4.16 效能與最佳實踐

**Bundle size**：

- CSS variables 本身極輕（每個 token 約 20–40 bytes）
- 1000 個 token 約 30KB，gzip 後 5KB 以下

**避免不必要的 build 產物**：

- 不要每個元件都產一份 CSS（讓 Tailwind 跟 PostCSS 處理 tree-shaking）
- Storybook 的 token 預覽走 dev only

**運作時切換主題的 FOUC 防範**：

`@nuxtjs/color-mode` 預設加 inline script 在 `<head>` 提前套用，正確設定即可避免閃爍。確認 `nuxt.config.ts` 的 `colorMode` 設定不要關閉這個 script。

### 4.17 導入檢核清單

導入前確認：

- [ ] 設計師端有共用 token 工具（Tokens Studio 或 Figma Variables）
- [ ] 確認 SPEC 三模組哪些先用、哪些緩
- [ ] 工具版本與 SPEC 2025.10 對齊度檢查
- [ ] CI 自動 build 與防呆已建立
- [ ] 至少一支 Storybook story 文檔化 token
- [ ] 元件層全部走 token，無 hardcoded 色值

導入後監控：

- [ ] PR 中是否有人寫死色值（stylelint 防呆）
- [ ] Token 數量增長速度（每月 +N 個是健康，+100 個要檢討）
- [ ] Deprecated token 清理週期（建議季度）

---

## 系列總結

| 章節 | 你應該帶走的一句話 |
|---|---|
| [00 總覽](00-overview.md) | DTCG 是把 Figma / SD / Tailwind / iOS 多種「方言」統一的官方標準 |
| [01 Format](01-format.md) | tokens.json 的核心是 `$value` + `$type` + 大括號別名，其餘都是進階 |
| [02 Color](02-color.md) | OKLCH 是 2026 年新案首選，sRGB 仍是相容退場方案 |
| [03 Resolver](03-resolver.md) | 用 sets + modifiers 取代 N 份重複 token，但工具支援還在追趕 |
| [04 Nuxt 實戰](04-nuxt-integration.md) | Style Dictionary v5 + Tailwind v4 + `@nuxtjs/color-mode` 三件套是 2026 年 Nuxt 專案的甜蜜點 |

---

## 延伸閱讀

- DTCG 官網：https://www.designtokens.org/
- Style Dictionary：https://styledictionary.com/
- Terrazzo：https://terrazzo.app/
- Tokens Studio for Figma：https://tokens.studio/
- Nuxt UI v3：https://ui.nuxt.com/
- Tailwind CSS v4：https://tailwindcss.com/
- `@nuxtjs/color-mode`：https://color-mode.nuxtjs.org/
- Radix Colors：https://www.radix-ui.com/colors
- CSS Color Level 4：https://www.w3.org/TR/css-color-4/
