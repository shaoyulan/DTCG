# 第 2 章：Color 模組 —— 顏色不只是 #RRGGBB

> 對應 SPEC 章節：[Design Tokens Color Module 2025.10](https://www.designtokens.org/tr/2025.10/color/)
>
> 本章你會學到：為什麼 2026 年寫前端要懂色彩空間、SPEC 為什麼定義 14 種、哪幾種你「現在就會用到」，以及 Tailwind v4 與 Nuxt UI v3 的 OKLCH-first 策略。
>
> 💡 **想動手玩？** 互動版有 OKLCH 拾色器、HSL vs OKLCH 感知對比、漸層插值比較：[02-color.html](02-color.html)。

---

## 銜接：上一章我們用了什麼、這一章要解決什麼

第 1 章所有顏色範例都寫成 `"$value": "#0066ff"`（字串形式的 hex）。SPEC 接受這種寫法，**最簡單的情況也夠用**。

但「夠用」不等於「夠精準」。hex 只能表達 sRGB 色域中的色，當你要：

- 利用 iPhone Pro 螢幕的廣色域（Display P3）
- 跨平台保證「設計師看到的顏色」與「使用者看到的顏色」一致
- 生成乾淨的色階（讓 50/100/.../900 每階亮度感知一致）

…hex 就不夠了。本章帶你看 SPEC 提供的「另一種寫法」與背後的色彩科學。

---

## 基礎篇

### 2.1 一張圖看懂「為什麼 #0066ff 不夠用」

打開你的 iPhone 14 Pro，把同一張圖在 Safari 跟 LINE 開來看 — 紅色看起來不一樣鮮。原因：

- **sRGB**（網頁標準色域）能表達的紅色範圍，比 iPhone Pro 螢幕能顯示的範圍**小**
- 也就是說，你寫 `#ff0000`，螢幕能顯示更鮮的紅，但你「叫不出來」

設計圈這幾年在做的事就是：**讓設計師能寫出更廣色域的顏色，並讓前端能正確輸出到所有螢幕**。SPEC Color 模組就是這個工作的標準化成果。

### 2.2 新的 Color Token 長相

舊 DTCG / Style Dictionary 寫法：

```json
{ "color": { "brand": { "$value": "#0066ff", "$type": "color" } } }
```

SPEC 2025.10 引入更精確的 **color object**：

```json
{
  "color": {
    "brand": {
      "$type": "color",
      "$value": {
        "colorSpace": "srgb",
        "components": [0.0, 0.4, 1.0],
        "alpha": 1,
        "hex": "#0066ff"
      }
    }
  }
}
```

- `colorSpace`：色彩空間名稱（後面有 14 種全表）
- `components`：該色彩空間的座標值
- `alpha`：透明度 0–1，預設 1
- `hex`：選填，當作 sRGB fallback

**`components` 怎麼讀？關鍵：0–1 範圍、座標意義依 colorSpace 而定。**

| colorSpace | 第一個 component | 第二個 | 第三個 | 範例（`#0066ff` ≈ R=0, G=102, B=255） |
|---|---|---|---|---|
| `srgb` | R 紅 (0–1) | G 綠 (0–1) | B 藍 (0–1) | `[0, 0.4, 1]`（102÷255≈0.4，255÷255=1） |
| `hsl` | H 色相 (0–360) | S 飽和度 (0–1) | L 亮度 (0–1) | `[218, 1, 0.5]` |
| `oklch` | L 亮度 (0–1) | C 飽和度 (≈0–0.4) | H 色相 (0–360) | `[0.547, 0.242, 263]` |

⚠️ **注意**：`srgb` 的 components 不是 0–255 的 RGB，**而是 0–1 的比例**。要從 hex 換算：每兩位 hex（如 `66`）轉成十進制（102）再除 255 = 0.4。

**兩種寫法在 SPEC 都合法**。基礎篇先用 hex 字串就好，進階篇與第 4 章再換 object 形式（並會看到工具實際支援度差異）。

### 2.3 `none` 關鍵字

某些色彩空間裡某個分量「不適用」時，用 `none` 標示：

```json
{
  "$type": "color",
  "$value": {
    "colorSpace": "hsl",
    "components": ["none", 0, 0.5]
  }
}
```

例如純黑色在 HSL 空間色相沒意義。`none` 在 CSS Color Level 4 也有同樣概念。

### 2.4 你「現在就會用到」的 5 個色彩空間

| 色彩空間 | 何時用 | CSS 寫法 |
|---|---|---|
| **sRGB** | 預設、相容性最好 | `rgb(0 102 255)` / `#0066ff` |
| **HSL** | 容易理解的色相/飽和/亮度 | `hsl(218 100% 50%)` |
| **OKLCH** | 2026 年新案首選 | `oklch(0.55 0.22 264)` *（藍色，與 hex 並非 1:1 對應，見下方註解）* |
| **Display P3** | 廣色域顯示器專屬 | `color(display-p3 0 0.4 1)` |
| **Lab / OKLAB** | 漸層計算、色彩距離計算 | `oklab(0.55 -0.1 -0.2)` |

其他 9 種（A98 RGB、ProPhoto、Rec 2020、XYZ-D50/D65 等）多半是專業攝影、影視、列印場景，前端較少直接用。

> **註：OKLCH 與 hex 的對應**：本教學許多範例用 `oklch(0.55 0.22 264)` 當作「藍色」示意，但這個 OKLCH 經瀏覽器 gamut mapping 後對應到的 sRGB hex 約是 `#2b5fcc`（**不是** `#0066ff`）。要精準對應 `#0066ff` 需用 `oklch(0.547 0.242 263.45)`。實務上：你選的是「OKLCH 三個數字」，hex 是其在 sRGB 色域內的「顯示結果」，兩者沒有 1:1 換算公式，端看你用什麼工具產生與顯示。互動版 [02-color.html](02-color.html) DEMO 1 可即時看到任一 OKLCH 值對應的 hex。

### 2.5 OKLCH 為什麼是甜蜜點？

OKLCH = **O**K **L**ightness **C**hroma **H**ue：

- **L**：感知亮度（0 = 黑，1 = 白）— 跟人眼一致
- **C**：飽和度（0 = 灰，越大越鮮，無上限）
- **H**：色相角度（0–360°）

**好處**：

1. **感知均勻**：`L=0.5` 的紅色跟 `L=0.5` 的藍色「看起來一樣亮」。sRGB 做不到
2. **修改直覺**：要做 hover 色「亮 10%」？把 L 加 0.1 就好。HSL 的 L 對紅色加 10% 會慘
3. **瀏覽器支援好**：2023 起 Safari/Chrome/Firefox 全支援
4. **Tailwind v4 預設選它**

範例：把 brand primary 做成五階：

```json
{
  "color": {
    "brand": {
      "50": {
        "$type": "color",
        "$value": { "colorSpace": "oklch", "components": [0.97, 0.02, 264] }
      },
      "500": {
        "$type": "color",
        "$value": { "colorSpace": "oklch", "components": [0.55, 0.22, 264] }
      },
      "900": {
        "$type": "color",
        "$value": { "colorSpace": "oklch", "components": [0.20, 0.10, 264] }
      }
    }
  }
}
```

從 50 到 900 只調 L 與 C，色相 H 固定。這在 sRGB 是做不到的「乾淨色階」。

### 2.6 Tailwind CSS v4 對齊 SPEC

Tailwind v4 預設整個 palette 改用 OKLCH，跟 Color 模組精神完全對齊。`@theme` 用法：

```css
/* assets/css/main.css */
@import "tailwindcss";

@theme {
  --color-brand-50: oklch(0.97 0.02 264);
  --color-brand-500: oklch(0.55 0.22 264);
  --color-brand-900: oklch(0.20 0.10 264);
}
```

之後 `.bg-brand-500`、`.text-brand-900` 直接可用。

**整合流程**：

```
tokens.json (DTCG)
    │
    ▼ Style Dictionary v5 build
    │
assets/css/tokens.css (--color-brand-500: oklch(...))
    │
    ▼ Tailwind v4 @theme 讀
    │
.bg-brand-500 utility class
    │
    ▼ Nuxt 元件
    │
<button class="bg-brand-500">
```

### 2.7 Nuxt UI v3 的色階哲學

Nuxt UI v3 提供 `primary` / `neutral` 兩個語意色，使用者只要：

```ts
// app.config.ts
export default defineAppConfig({
  ui: {
    colors: {
      primary: 'blue',
      neutral: 'slate'
    }
  }
});
```

底層 Nuxt UI 會把 `blue` 拿來生成 50–950 階，套用到所有元件。這正是 SPEC 7.1 講的 **alias 層** — `primary` 是 alias，指向某個 base scale（`blue`）。

---

## 進階篇

### 2.8 14 種色彩空間全表

| # | colorSpace | 全名 | 用途 |
|---|---|---|---|
| 1 | `srgb` | sRGB | 預設、Web 相容、舊螢幕 |
| 2 | `srgb-linear` | sRGB Linear | 渲染管線中間色（去 gamma） |
| 3 | `hsl` | HSL | 直覺色相/飽和/亮度 |
| 4 | `hwb` | HWB | Hue/Whiteness/Blackness |
| 5 | `lab` | CIE Lab | 感知色彩距離 |
| 6 | `lch` | CIE LCh | Lab 的圓柱座標 |
| 7 | `oklab` | OK Lab | 改良版 Lab，更精準感知 |
| 8 | `oklch` | OK LCh | OKLab 圓柱座標，**前端最常用** |
| 9 | `display-p3` | Display P3 | Apple 廣色域標準 |
| 10 | `a98-rgb` | Adobe RGB (1998) | Adobe 廣色域 |
| 11 | `prophoto-rgb` | ProPhoto RGB | 攝影超廣色域 |
| 12 | `rec2020` | Rec. 2020 | 4K/8K 影視標準 |
| 13 | `xyz-d65` | XYZ (D65) | 基礎參考色彩空間 |
| 14 | `xyz-d50` | XYZ (D50) | 印刷業常用 |

**前端實戰建議**：

- **新專案首選**：OKLCH
- **要相容 IE/舊瀏覽器**：sRGB hex
- **iOS/macOS App 整合**：Display P3
- **印刷品同步**：XYZ-D50 或 Lab

### 2.9 Gamut Mapping：當顏色塞不進去

當你寫了一個 Display P3 顏色，使用者裝置只能顯示 sRGB，就需要 **gamut mapping** — 把超出範圍的色「找一個最接近的」塞進去。

SPEC 規定工具要能做這件事，常見演算法：

- **Clip**：直接砍掉超界分量（最快、最醜）
- **CSS Color 4 演算法**：保持色相，調飽和度往內收（推薦）
- **Perceptual**：保持感知距離最近的色

CSS 的 `@supports` 是實務上的退場機制：

```css
.btn {
  background: oklch(0.55 0.22 264);  /* 預設 */
}

@supports (color: display-p3 0 0 0) {
  .btn {
    background: color(display-p3 0 0.4 1);  /* 廣色域裝置額外鮮豔 */
  }
}
```

**Style Dictionary v5 怎麼做**：需要自寫 transform 把 OKLCH 轉成多個 CSS variable 變體輸出，或產 `color-mix()` 表達式。

### 2.10 Interpolation：漸層在不同色彩空間長不一樣

從紅 (`#ff0000`) 漸層到藍 (`#0000ff`)：

- **在 sRGB 空間插值**：中間會變暗濁的紫灰色
- **在 OKLAB 空間插值**：中間是亮紫色，亮度一致

CSS Color 4 提供語法：

```css
.gradient {
  background: linear-gradient(
    in oklch,
    oklch(0.6 0.25 27),
    oklch(0.6 0.25 264)
  );
}
```

**DTCG gradient token** 也可以指定插值空間：

```json
{
  "gradient": {
    "brand-warm": {
      "$type": "gradient",
      "$value": {
        "interpolationColorSpace": "oklch",
        "colorStops": [
          { "color": "{color.red.500}", "position": 0 },
          { "color": "{color.purple.500}", "position": 1 }
        ]
      }
    }
  }
}
```

### 2.11 命名分類三層：Base / Alias / Component

SPEC 7.1 章節定義了三種 token 角色，這也是設計系統圈通行的命名哲學：

```
┌─────────────────┐
│  Component      │  button-primary-bg, card-shadow
│  (元件層)       │  ← 最具體、最會變
├─────────────────┤
│  Alias          │  primary, danger, surface-elevated
│  (語意層)       │  ← 設計意圖
├─────────────────┤
│  Base           │  blue-500, slate-100, white
│  (基底層)       │  ← 純色，最穩定
└─────────────────┘
```

**規則**：

- Base 只有具體色值，無語意
- Alias 引用 Base，加上語意（「主色」「危險」「表層」）
- Component 引用 Alias，加上元件上下文

範例：

```json
{
  "color": {
    "base": {
      "blue-500": { "$value": "oklch(0.55 0.22 264)", "$type": "color" }
    },
    "alias": {
      "primary": { "$value": "{color.base.blue-500}", "$type": "color" }
    },
    "component": {
      "button-primary-bg": { "$value": "{color.alias.primary}", "$type": "color" }
    }
  }
}
```

**好處**：要換品牌色，只動 `alias.primary` 一行。

**何時不要做 Component 層**：元件數量少、變化不多時直接用 Alias 即可。三層架構是「**可選的**」，不是越多越專業。

### 2.12 命名策略對照

SPEC 7.2 列舉常見命名法：

| 策略 | 範例 | 適用 |
|---|---|---|
| Descriptive | `sky-blue` / `forest-green` | 品牌色少、語意化 |
| **Numerical ordered** | `blue-50` / `blue-500` / `blue-900` | **Tailwind 通用** |
| Numerical bounded | `blue-1` / `blue-2` / ... `blue-12` | Radix Colors 風格 |
| Computer generated | `primary-tone-50` | 全自動產色階 |

**實務建議**：Numerical ordered 是最熟悉、工具支援最好的選擇。Bounded（Radix Colors 的 12 階）對 a11y 對比度有最強保證，但學習曲線陡。

### 2.13 Radix Colors：值得參考的 Bounded scale

Radix 把每個顏色固定切 12 階，每階都有明確「該用在哪」的語意：

| 階 | 用途 |
|---|---|
| 1–2 | App 背景 |
| 3–5 | 元件背景（hover/active） |
| 6–8 | 邊框 |
| 9 | **品牌實色** |
| 10 | 品牌 hover |
| 11–12 | 文字 |

若你用 Radix 風格，可以這樣表達：

```json
{
  "color": {
    "brand": {
      "$type": "color",
      "1":  { "$value": "..." },
      "2":  { "$value": "..." },
      "...":"...",
      "12": { "$value": "..." }
    }
  }
}
```

對 a11y 友善（11/12 階對 1/2 階保證有足夠對比）。

### 2.14 Future Color Space Support

SPEC 4.3 章節留了擴充空間，未來可能加入：

- HDR 色彩空間（如 ICtCp）
- Wide gamut 子集（如 Apple 的 Extended sRGB）
- 自訂色彩空間（透過 ICC profile 引用）

實務上不用現在擔心，但設計工具選型時可以問廠商「未來怎麼跟進」。

### 2.15 Style Dictionary v5 處理 Color object 的現實

SD v5 對「色彩物件」的支援不完整。實務上：

**方案 A：仍用 hex 字串**（最務實）

```json
{ "$type": "color", "$value": "#0066ff" }
```

讓 SD 輸出 hex，CSS 端寫死 sRGB。簡單但放棄廣色域。

**方案 B：直接寫 CSS function 字串**（取巧）

```json
{ "$type": "color", "$value": "oklch(0.55 0.22 264)" }
```

SD 透傳，CSS 拿到就是 `oklch(...)`。SPEC 嚴格說不合規，但工作。

**方案 C：自寫 transform 把 color object 轉 CSS**（規範）

```js
StyleDictionary.registerTransform({
  name: 'color/dtcg-to-css',
  type: 'value',
  filter: (token) => token.$type === 'color' && typeof token.$value === 'object',
  transformer: (token) => {
    const { colorSpace, components, alpha = 1, hex } = token.$value;
    if (colorSpace === 'oklch') {
      return `oklch(${components[0]} ${components[1]} ${components[2]}${alpha < 1 ? ` / ${alpha}` : ''})`;
    }
    if (colorSpace === 'display-p3') {
      return `color(display-p3 ${components.join(' ')}${alpha < 1 ? ` / ${alpha}` : ''})`;
    }
    return hex || token.$value;
  }
});
```

**推薦**：方案 B 開新案最快，方案 C 給有資源的團隊。

---

## 練習題

1. 把你目前 Tailwind config 裡的 brand primary 用 OKLCH 重寫，並 build 出 50/100/500/900 四階
2. 用 `oklch()` 寫一條漸層，跟 `linear-gradient(in oklch, ...)` 比較直接 sRGB 漸層的視覺差異
3. 為元件「危險按鈕」設計 Base/Alias/Component 三層 token（base=`red-500`、alias=`danger`、component=`button-danger-bg`）
4. **進階**：用 SD v5 自寫一個 transform，把 SPEC color object 形式自動轉成 OKLCH CSS function

---

## 下一章預告

[03-resolver.md](03-resolver.md)：Resolver 模組 — 一份 token 怎麼跑出 light/dark/品牌 A/B/RWD 所有組合。

我們會用 `sets` + `modifiers` 解決「12 份重複 token」問題，並把它對應到 `@nuxtjs/color-mode` 與 CSS cascade 的世界。
