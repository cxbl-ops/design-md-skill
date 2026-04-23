---
name: design-md
description: 为项目生成 DESIGN.md 设计系统文件（Google Labs 规范）。让 AI 编码助手在生成 UI 代码时始终遵循统一的视觉规范。触发场景：用户要求创建设计系统、统一 UI 风格、生成 DESIGN.md、或为项目定义颜色/字体/间距规范。
triggers:
  - DESIGN.md
  - 设计系统
  - design system
  - 视觉规范
  - UI 风格统一
  - 颜色规范
  - 字体规范
---

# DESIGN.md Skill

基于 Google Labs 的 DESIGN.md 规范（https://github.com/google-labs-code/design.md）。

## 什么是 DESIGN.md

在项目根目录放一个 `DESIGN.md` 文件，用结构化格式描述设计系统，让 AI 编码助手读懂并始终遵循这套视觉规范生成代码。

文件结构：
- YAML front matter：机器可读的 design tokens（颜色、字体、间距、圆角等）
- Markdown body：人类可读的设计理念说明

## Token Schema

```yaml
---
version: alpha
name: <设计系统名称>
description: <可选描述>
colors:
  primary: "#hex"
  secondary: "#hex"
  tertiary: "#hex"
  neutral: "#hex"
typography:
  h1:
    fontFamily: <字体名>
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
  body-md:
    fontFamily: <字体名>
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-sm:
    fontFamily: <字体名>
    fontSize: 12px
    fontWeight: 500
rounded:
  sm: 4px
  md: 8px
  lg: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    borderRadius: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
---
```

Token 类型规则：
- Color：必须以 # 开头的 hex 值
- Dimension：数字 + 单位（px / em / rem）
- Token Reference：`{path.to.token}` 引用其他 token
- Typography：包含 fontFamily / fontSize / fontWeight / lineHeight / letterSpacing

## Markdown Body 章节顺序

必须按此顺序（可省略但不可乱序）：

1. Overview（也叫 Brand & Style）— 品牌个性、目标用户、情感基调
2. Colors — 色板说明，每个颜色的语义角色
3. Typography — 字体策略，各级别用途
4. Layout（也叫 Layout & Spacing）— 布局和间距策略
5. Elevation & Depth — 阴影层级
6. Shapes — 圆角策略
7. Components — 组件级规范
8. Do's and Don'ts — 禁止和推荐用法

## 工作流程

### Step 1：了解项目
询问或分析：
- 项目类型（SaaS / 电商 / 工具 / 内容平台）
- 目标用户（年龄、使用场景）
- 风格偏好（现代简约 / 活泼 / 专业严肃 / 暗色系）
- 技术栈（Vue / React / 原生 CSS / Tailwind）
- 是否有品牌色

### Step 2：生成 DESIGN.md
根据项目信息生成完整的 DESIGN.md，放在项目根目录。

### Step 3：验证（可选）
```bash
npx @google/design.md lint DESIGN.md
```

对比两个版本：
```bash
npx @google/design.md diff DESIGN.md DESIGN-v2.md
```

### Step 4：在代码中应用
生成 UI 代码时，始终引用 DESIGN.md 中的 token 值，不硬编码颜色/字体/间距。

## 示例：Vue3 + Tailwind 项目

生成 DESIGN.md 后，同步生成 tailwind.config.js：

```js
// 从 DESIGN.md tokens 映射到 Tailwind
export default {
  theme: {
    extend: {
      colors: {
        primary: '#1A1C1E',
        secondary: '#6C7278',
        tertiary: '#B8422E',
        neutral: '#F7F5F2',
      },
      borderRadius: {
        sm: '4px',
        md: '8px',
        lg: '16px',
      },
      spacing: {
        xs: '4px',
        sm: '8px',
        md: '16px',
        lg: '24px',
        xl: '48px',
      }
    }
  }
}
```

## 注意事项

- Token Reference 只能引用 primitive 值，components 内可引用 composite（如 `{typography.label-md}`）
- 颜色必须是 sRGB hex，不支持 hsl/rgb 格式
- 字体名如含空格无需引号（YAML 会正确解析）
- DESIGN.md 是活文档，随项目迭代更新
