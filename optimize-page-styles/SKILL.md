---
name: optimize-page-styles
description: 优化 Vue 页面、示例页或 playground 中的样式。将硬编码颜色、字号、间距、圆角等替换为项目已有设计 token 或 CSS 自定义属性，整理 class 命名，清理可由主题变量接管的暗色模式覆盖；不改业务逻辑。
---

# 优化 Vue 页面样式：Token + 命名收口

本 Skill 用于优化 Vue 页面、文档示例页或 playground 中的样式：减少硬编码设计值，统一 class 命名，清理重复暗色模式覆盖，并保持模板与样式选择器同步。

## 职责边界

- 只负责页面或示例中的 `<style>`、样式 class，以及必要的模板 class 同步修改。
- 不负责组件源码样式重构，除非用户明确指定目标是组件内部样式。
- 不负责 Demo 逻辑、业务逻辑、文档迁移。
- 不新增一套设计系统；优先使用项目已有 token。

## 前置探测

先查看项目样式体系：

- 页面目录：`src/pages`、`src/views`、`examples`、`playground`、`docs/examples`。
- 样式语言：CSS、SCSS、Less、PostCSS、CSS Modules、Tailwind/UnoCSS。
- token 来源：`variables.scss`、`tokens.scss`、`:root` CSS vars、theme files、utility config。
- 全局注入：确认 Sass 变量是否已全局注入；未确认时不要删除必要 `@use`。
- class 规范：BEM、CSS Modules、utility class、项目自定义前缀。
- 暗色模式：`data-theme`、`.theme-dark`、media query、组件库主题类。

## 优化目标

- 硬编码颜色、字号、间距、圆角、边框等改用项目 token。
- 模板 class 与样式选择器一一对应。
- 泛化 class 名收敛为有归属的语义名称。
- 可由 token 自动适配的暗色模式覆盖被清理。
- 保留布局、交互和业务逻辑不变。

## Class 命名规则

优先沿用项目已有规范。无规范时使用 BEM：

| 要素 | 格式 | 示例 |
| --- | --- | --- |
| Block | `block-name` | `user-card` |
| Element | `block-name__element` | `user-card__avatar` |
| Modifier | `block-name--modifier` | `user-card--active` |
| State | `is-state` | `is-disabled` |

页面级 Block 可使用 `page-<name>`，独立功能区可使用自己的 Block。

常见修正：

- `.content` → `.page-profile__content`
- `.title` → `.page-profile__title`
- `.section` → `.page-profile__section`
- `.demo-row` → `.page-button__row`
- `.card-active` → `.card--active`
- `.nested-popup-title` → `.nested-popup__title`

## Token 替换原则

### 1. 颜色

- 文本色使用项目 text token。
- 背景色使用 surface/background token。
- 边框色使用 border/divider token。
- 品牌色、成功、警告、危险使用语义状态 token。
- 不确定语义时保留原值并标记原因，不随意替换。

### 2. 字号与行高

- 使用项目 typography token。
- 如果替换字号，检查对应 line-height 是否也应使用同级 token。
- 保留特殊展示字号，除非项目有明确 token。

### 3. 间距、圆角、边框

- margin/gap 使用 spacing token。
- padding 使用 spacing 或 padding token，按项目习惯。
- border-radius 使用 radius token。
- border-width 使用 stroke/border-width token。
- 固定宽高只有在项目有 size token 且语义明确时替换。

### 4. 内联样式

- 模板字符串、`style`、`custom-style` 中不能使用 Sass 变量时，使用 CSS 自定义属性。
- 动态样式对象可引用 CSS var 字符串，例如 `color: 'var(--app-color-text)'`。
- 不把复杂运行时表达式硬改成静态 token。

## 暗色模式清理

当浅色和暗色覆盖只是在替换颜色，并且项目 token 已能随主题自动变化时，可以删除对应暗色覆盖。

保留以下暗色覆盖：

- 暗色模式下布局、尺寸或动效确实不同。
- token 无法表达的特殊图片、阴影、透明度调整。
- 项目还没有完整 dark token，删除会造成视觉回退。

## 执行步骤

1. 扫描目标文件中的硬编码值和 class 名。
2. 读取项目 token 定义和同类页面写法。
3. 建立替换映射：每个硬编码值对应 token、保留原因或待确认项。
4. 同步修改模板 class 与样式选择器。
5. 用项目 token 替换颜色、字号、间距、圆角、边框等。
6. 检查并清理可由 token 接管的暗色模式覆盖。
7. 移除确认为多余的样式引入；不确定时保留。
8. 运行可用的 lint、类型检查、样式构建或页面诊断。

## 扫描建议

优先使用 `rg`：

```bash
rg -n "class=|#[0-9a-fA-F]{3,8}|rgba?\\(|font-size:|line-height:|padding:|margin:|gap:|border-radius:|border:|background" <target-file>
```

也要检查：

- `:class` 动态类名。
- `:style` 动态样式。
- scoped 样式中的深度选择器。
- 未使用的 class 选择器。

## 验收清单

- 目标文件无明显可替换的硬编码设计值残留。
- class 命名符合项目规范，模板与样式同步。
- token 替换语义合理，未引用不存在的变量。
- 暗色模式覆盖只保留必要部分。
- 没有改动业务逻辑或 Demo 行为。
- 当前文件通过项目可用的静态检查或说明无法运行的原因。

## 输出格式

完成后说明：

- 修改了哪些文件。
- 替换了哪些类型的硬编码值。
- 重命名了哪些主要 class。
- 删除或保留暗色模式覆盖的原因。
- 验证命令和结果。
