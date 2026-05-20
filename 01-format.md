# 第 1 章：Format 模組 —— tokens.json 怎麼寫

> 對應 SPEC 章節：[Design Tokens Format Module 2025.10](https://www.designtokens.org/tr/2025.10/format/)
>
> 本章你會學到：token 的最小單位、Group 巢狀結構、別名引用語法、Composite Types，以及如何用 Style Dictionary v5 把這些 JSON 轉成 CSS variables。
>
> 💡 **想動手玩？** 互動版有 token playground、Base/Alias/Component 視覺化、Typography 即時預覽：[01-format.html](01-format.html)。建議讀完本章基礎篇後開來練。

---

## 基礎篇

### 1.1 最小可行 Token

把這段存成 `tokens.json`，就是合法的 DTCG token 檔：

```json
{
  "color": {
    "brand": {
      "primary": {
        "$value": "#0066ff",
        "$type": "color"
      }
    }
  }
}
```

讀法：

- 巢狀 object 表示「分類」，這裡 `color → brand → primary` 像命名空間
- 葉節點如果有 `$value`，它就是一個 **token**
- `$value` 是必填，`$type` 強烈建議填

> **記住 `$` 開頭**：所有 DTCG 保留欄位都以 `$` 開頭，避免跟你自訂的子分類撞名。

### 1.2 Token 的四個基本欄位

| 欄位 | 必填 | 說明 |
|---|---|---|
| `$value` | ✅ | 實際值。可以是字串、數字、物件、或別名引用 |
| `$type` | 建議 | 型別。例：`color` / `dimension` / `fontFamily` / `duration` |
| `$description` | 選 | 一句說明，會被工具拿去產 Storybook 文檔 |
| `$extensions` | 選 | 給自家工具的自由欄位，命名空間用 reverse-DNS（例：`com.figma.tokens-studio`） |

舉個完整的：

```json
{
  "color": {
    "brand": {
      "primary": {
        "$value": "#0066ff",
        "$type": "color",
        "$description": "品牌主色，用於 CTA 按鈕、連結、品牌標記",
        "$extensions": {
          "com.figma.tokens-studio": {
            "modify": { "type": "lighten", "value": "0.1" }
          }
        }
      }
    }
  }
}
```

### 1.3 Group：巢狀就是命名空間

任何沒有 `$value` 的 object 都叫 **Group**。Group 可以無限巢狀，常見三層結構：

```
color
├── brand
│   ├── primary       ← token
│   └── secondary     ← token
├── semantic
│   ├── danger        ← token
│   └── success       ← token
└── neutral
    ├── 50            ← token
    ├── 100           ← token
    └── ...
```

讀者在 CSS 端看到的會是 `--color-brand-primary` 這樣的命名（取決於 Style Dictionary 怎麼轉）。

### 1.4 別名（Alias）：一個值打通整棵樹

token 可以引用另一個 token。語法是大括號 + dot path：

```json
{
  "color": {
    "brand": {
      "primary": { "$value": "#0066ff", "$type": "color" }
    },
    "action": {
      "default": {
        "$value": "{color.brand.primary}",
        "$type": "color"
      },
      "hover": {
        "$value": "{color.brand.primary}",
        "$type": "color"
      }
    }
  }
}
```

讀法：

- `color.action.default` 的值等於 `color.brand.primary` 的值
- 如果 brand.primary 改色，action.default 自動跟著變
- 這就是 **base / alias / component** 三層架構的核心

### 1.5 進到 Style Dictionary v5

> **重要**：以下安裝步驟與設定**缺一不可**。SD v5 預設只認識自家舊格式（`value` 而非 `$value`），要讀 DTCG 格式需先處理 token。本教學使用 `@tokens-studio/sd-transforms` 這個社群套件（同時負責「讓 SD 讀懂 DTCG」與「Tokens Studio 舊格式自動轉新格式」）。

**Step 1 — 裝套件**：

```bash
pnpm add -D style-dictionary @tokens-studio/sd-transforms
```

**Step 2 — 寫設定檔** `style-dictionary.config.mjs`：

```js
import StyleDictionary from 'style-dictionary';
import { register } from '@tokens-studio/sd-transforms';

// 把 @tokens-studio/sd-transforms 提供的 transforms 與 preprocessor
// （包含名為 'tokens-studio' 的 preprocessor）註冊進 SD
register(StyleDictionary);

export default {
  source: ['tokens/**/*.json'],
  preprocessors: ['tokens-studio'],   // 字串需在 register() 之後才能引用
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'assets/css/',
      files: [
        {
          destination: 'tokens.css',
          format: 'css/variables'
        }
      ]
    }
  }
};
```

⚠️ **如果你跳過 `register()` 而直接寫 `preprocessors: ['tokens-studio']`**：SD 會丟錯 `Preprocessor "tokens-studio" not found`。這是初學者最常踩的坑。

**Step 3 — 純 SPEC 形式的替代寫法**：如果你的 tokens.json **完全遵循 DTCG 2025.10**（沒有任何舊式 `value` / `type` 欄位），可以**完全不裝 sd-transforms**，因為 SD v5 已內建讀取 `$value` / `$type` 的能力，僅需移除 `preprocessors` 那一行即可。但實務上 Tokens Studio 匯出檔常混合新舊欄位，因此教學以 sd-transforms 為主。

跑起來：

```bash
pnpm style-dictionary build
```

輸出 `assets/css/tokens.css`：

```css
:root {
  --color-brand-primary: #0066ff;
  --color-action-default: #0066ff;
  --color-action-hover: #0066ff;
}
```

### 1.6 Nuxt 端接入

`nuxt.config.ts`：

```ts
export default defineNuxtConfig({
  css: ['~/assets/css/tokens.css']
});
```

接著在任何 `.vue` 元件：

```vue
<template>
  <button class="cta">按我</button>
</template>

<style scoped>
.cta {
  background: var(--color-brand-primary);
  color: white;
  padding: 0.75rem 1.5rem;
}

.cta:hover {
  background: var(--color-action-hover);
}
</style>
```

到這裡你已經跑通最基本的 DTCG → Style Dictionary → Nuxt 流程。

---

## 進階篇

### 1.7 `$type` 繼承規則

`$type` 可以寫在 Group 上，整組子 token 都繼承：

```json
{
  "color": {
    "$type": "color",
    "brand": {
      "primary": { "$value": "#0066ff" },
      "secondary": { "$value": "#ff6b00" }
    },
    "neutral": {
      "50": { "$value": "#fafafa" },
      "900": { "$value": "#171717" }
    }
  }
}
```

子 token 沒有 `$type` 時往上找最近的祖先。**好處**是 DRY，**壞處**是換 Group 父層的 `$type` 會默默影響所有子 token，code review 要警覺。

### 1.8 大括號別名 vs JSON Pointer `$ref`

SPEC 2025.10 提供 **兩種引用語法**，差別關鍵在「能不能引用 sub-property」。

**A. 大括號別名（dot path）— 整顆 token 引用**

```json
{
  "color": {
    "action": {
      "default": { "$value": "{color.brand.primary}", "$type": "color" }
    }
  }
}
```

只能引用「另一顆完整的 token」。

**B. JSON Pointer `$ref` — 可引用任意 sub-property**

```json
{
  "shadow": {
    "elevation-1": {
      "$type": "shadow",
      "$value": {
        "color": { "$ref": "#/color/neutral/900/$value" },
        "offsetX": "0px",
        "offsetY": "2px",
        "blur": "4px",
        "spread": "0px"
      }
    }
  }
}
```

`#/color/neutral/900/$value` 是 RFC 6901 JSON Pointer 路徑。可以指到任何深層欄位。

**工具支援度警示（2026 Q2）**：

| 工具 | 大括號 `{token.path}` | JSON Pointer `$ref` |
|---|---|---|
| Style Dictionary v5 | ✅ 原生支援 | ❌ 尚未原生支援，需 preprocessor |
| Terrazzo | ✅ | ✅ |
| Tokens Studio | ✅ | ⚠️ 部分 |

**實務建議**：日常用大括號別名，需要引用 composite token 的 sub-property 時才用 `$ref`，並評估你的工具是否支援。

### 1.9 Composite Types：複合型 Token

有些設計值天生由多個欄位組成，SPEC 為它們定義了固定結構：

#### Typography

```json
{
  "typography": {
    "heading-1": {
      "$type": "typography",
      "$value": {
        "fontFamily": "{font.family.sans}",
        "fontSize": "{dimension.font.4xl}",
        "fontWeight": 700,
        "lineHeight": 1.2,
        "letterSpacing": "-0.02em"
      }
    }
  }
}
```

SD v5 會把它展開成多個 CSS variables：

```css
:root {
  --typography-heading-1-font-family: ...;
  --typography-heading-1-font-size: ...;
  --typography-heading-1-font-weight: 700;
  --typography-heading-1-line-height: 1.2;
}
```

或你可以自寫 transformer 產 `@apply` 用的 utility class。

#### Shadow（可疊加陣列）

```json
{
  "shadow": {
    "elevation-2": {
      "$type": "shadow",
      "$value": [
        {
          "color": "#00000014",
          "offsetX": "0px",
          "offsetY": "1px",
          "blur": "2px",
          "spread": "0px"
        },
        {
          "color": "#0000000a",
          "offsetX": "0px",
          "offsetY": "2px",
          "blur": "4px",
          "spread": "0px"
        }
      ]
    }
  }
}
```

陣列代表多層陰影疊加，輸出 CSS：

```css
--shadow-elevation-2: 0px 1px 2px 0px #00000014, 0px 2px 4px 0px #0000000a;
```

#### 其餘 Composite Types 全表

| 型別 | 子欄位 | 對應 CSS |
|---|---|---|
| `border` | `color` / `width` / `style` | `border` |
| `transition` | `duration` / `delay` / `timingFunction` | `transition` |
| `shadow` | `color` / `offsetX` / `offsetY` / `blur` / `spread` | `box-shadow` |
| `gradient` | `colorStops[]` | `linear-gradient(...)` |
| `typography` | `fontFamily` / `fontSize` / `fontWeight` / `lineHeight` / `letterSpacing` | `font` shorthand |
| `strokeStyle` | `dashArray` / `lineCap` | SVG `stroke-*` |

### 1.10 `$deprecated`：優雅淘汰 Token

```json
{
  "color": {
    "legacy-blue": {
      "$value": "#0066ff",
      "$type": "color",
      "$deprecated": "改用 color.brand.primary，2026 Q3 移除"
    }
  }
}
```

可以是 `true` 或一個說明字串。**用法**：

- Storybook 顯示 token 時加紅標
- 自寫 ESLint plugin 偵測 `.vue` 用到 deprecated token 就警告
- CI 跑 `style-dictionary build --log-level warn` 列出所有 deprecated 使用

### 1.11 `$extensions`：自家工具加料

SPEC 不限制你存什麼，但要求用 **reverse-DNS 命名**避免衝突：

```json
{
  "color": {
    "brand": {
      "primary": {
        "$value": "#0066ff",
        "$type": "color",
        "$extensions": {
          "com.figma.tokens-studio": { "modify": { "type": "alpha", "value": "0.8" } },
          "com.mycompany.docs": { "exampleUsage": "<Button variant='primary'>" }
        }
      }
    }
  }
}
```

**慣例**：別亂塞跨工具會用到的資料進 `$extensions`，那些資料應該升級為標準欄位或自己提案進 SPEC。

### 1.12 File Format 細節

- **副檔名**：建議 `.tokens` 或 `.tokens.json`
- **MIME type**：`application/design-tokens+json`
- **編碼**：UTF-8
- **JSON Schema**：SPEC 附有 schema，可加進 VS Code 設定做即時驗證

VS Code 設定範例 `.vscode/settings.json`：

```json
{
  "json.schemas": [
    {
      "fileMatch": ["**/*.tokens.json"],
      "url": "https://design-tokens.github.io/community-group/format/schema.json"
    }
  ]
}
```

### 1.13 命名與字元限制

token 名稱（也就是 JSON 物件的 key）有幾條規則：

- **不可以** 用 `.` `{` `}` 開頭，因為這些字元被別名語法佔走
- 不應使用大寫和小寫只差一字的兄弟名稱（檔案系統不友善）
- 慣例用 `kebab-case` 或 `camelCase`，避免空格

**反例**：

```json
{
  "Color.Primary": { "$value": "#000" }  // ❌ 含 "."
}
```

### 1.14 Style Dictionary v5 與 SPEC 的真實落差

整理一張表（2026 Q2 現況）：

| SPEC 特性 | SD v5 支援 | 變通方式 |
|---|---|---|
| `$value` / `$type` / `$description` | ✅ | SD v5 已內建讀取；混雜舊格式時加 `@tokens-studio/sd-transforms` 的 `tokens-studio` preprocessor |
| 大括號別名 `{a.b.c}` | ✅ | 原生 |
| JSON Pointer `$ref` | ❌ | 自寫 preprocessor 或改用 Terrazzo |
| Color object (`{colorSpace, components}`) | ⚠️ 部分 | 自寫 transform |
| Composite types (Typography/Shadow…) | ✅ | 部分需自寫 format |
| `$deprecated` | ⚠️ 讀得到但不報警 | 自寫 action 偵測 |
| `$extensions` | ✅ | 透傳 |
| Resolver 模組 | ❌ | 用 SD 的 multi-platform 變通（見第 3 章） |

---

## 練習題

1. 用 DTCG 語法寫一份 `tokens.json`，包含三層：
   - `color.base.*`（純色：blue-500、green-500）
   - `color.semantic.*`（用 alias 指到 base：primary、success）
   - `color.action.*`（用 alias 指到 semantic：button-default）
2. 加一個 `typography.body` composite token，引用 `font.family.sans` 與 `dimension.font.base`
3. 用 Style Dictionary v5 build，檢查 CSS 輸出是否正確
4. **進階**：嘗試把 `shadow.elevation-2` 的 `color` 改成用 `$ref` 引用 `color.neutral.900` 的 `$value`，觀察 SD v5 是否能正確輸出

---

## 下一章預告

[02-color.md](02-color.md)：Color 模組 — 為什麼 `#0066ff` 已經不夠用了。

我們會看到 SPEC 為什麼搞了 14 種色彩空間、OKLCH 為什麼是 2026 年的甜蜜點、Display P3 與 sRGB 的 gamut mapping 怎麼回退，以及 Tailwind v4 的 OKLCH-first 策略怎麼跟 Color 模組對齊。
