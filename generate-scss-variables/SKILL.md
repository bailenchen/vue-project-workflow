---
name: generate-scss-variables
description: 为 Vue 项目的新组件或新特性生成符合当前设计系统的 SCSS 变量 / CSS 自定义属性，或检查现有变量命名、fallback、!default、token 使用是否合规。
applyTo: "**/*.scss"
---

# SCSS 变量生成与检查技能

本 Skill 用于两类工作：

1. 为新组件或现有组件的新属性生成 component-level SCSS 变量与 CSS 自定义属性。
2. 审计现有变量是否符合当前项目设计系统。

默认先探测项目已有 token 和变量前缀，不写死任何组件库前缀。

## 前置探测

开始前先查看：

- 样式入口：`src/styles`、`styles`、`theme`、`tokens`、`variables.scss`、`design-tokens`。
- 变量风格：SCSS 变量、CSS 自定义属性、Sass map、Tailwind/UnoCSS token。
- CSS 变量前缀：如 `--app-*`、`--brand-*`、`--el-*`，无前缀时按项目约定命名。
- SCSS 变量前缀：如 `$component-*`、`$app-component-*`。
- fallback token：颜色、字号、间距、圆角、边框、阴影等语义变量。
- 覆盖机制：是否使用 `!default`、theme class、CSS var fallback 或 mixin 注入。

如果项目已有变量命名规则文件，优先遵循该规则。

## 命名原则

无项目约定时使用以下通用格式：

```scss
$component-property: var(--project-component-property, $semantic-token) !default;
$component-element-property: var(--project-component-element-property, $semantic-token) !default;
$component-variant-property: var(--project-component-variant-property, $semantic-token) !default;
$component-element-property-state: var(--project-component-element-property-state, $semantic-token) !default;
```

建议顺序：

- 无元素：`组件名-变体-属性-状态`
- 有元素：`组件名-元素-属性-变体-状态`
- CSS 自定义属性与 SCSS 变量结构保持一致。
- 属性名清晰，不使用难懂缩写；项目已有 `bg`、`fg` 等短名时可沿用。

## 检查点

1. 结构：元素、变体、属性、状态顺序稳定。
2. CSS Var：如果项目使用 CSS 自定义属性，SCSS 变量应通过 `var(--prefix-name, fallback)` 暴露覆盖点。
3. Fallback：优先使用项目语义 token，避免硬编码颜色、间距、字号。
4. 默认值：组件库或可覆盖变量通常加 `!default`；应用内局部样式按项目习惯处理。
5. 一致性：同一组件内前缀、属性名和状态名保持一致。
6. 可维护：不要为一次性局部值生成公共变量。

## 生成示例

假设项目 CSS 变量前缀为 `--app`，语义 token 已有 `$color-surface`、`$color-text`、`$spacing-md`：

```scss
$card-bg: var(--app-card-bg, $color-surface) !default;
$card-color: var(--app-card-color, $color-text) !default;
$card-padding: var(--app-card-padding, $spacing-md) !default;
$card-header-color: var(--app-card-header-color, $color-text) !default;
$card-primary-bg: var(--app-card-primary-bg, $color-primary) !default;
```

如果项目只使用 CSS 自定义属性，也可以直接生成：

```scss
.theme-default {
  --app-card-bg: var(--app-color-surface);
  --app-card-color: var(--app-color-text);
  --app-card-padding: var(--app-spacing-md);
}
```

## 审计步骤

当用户要求“检查变量命名”“审计 SCSS 规范”时：

1. 读取目标样式文件和项目 token 定义。
2. 找出所有 SCSS 变量、CSS 自定义属性和硬编码设计值。
3. 对照项目规则检查命名顺序、前缀、fallback、`!default` 和 token 使用。
4. 输出问题清单：变量名、问题类型、原因、建议改法。
5. 只在用户要求或风险较低时直接应用修复；否则先给建议。

## 审计报告格式

````markdown
## SCSS 变量检查报告

结论：通过 / 需要修正

问题：
- `$card-bg-primary`：变体位置不符合当前规则，建议改为 `$card-primary-bg`。
- `$card-color: #333`：使用硬编码颜色，建议改为项目语义 token。

建议代码：
```scss
$card-primary-bg: var(--app-card-primary-bg, $color-primary) !default;
$card-color: var(--app-card-color, $color-text) !default;
```
````

## 任务指令

- 生成：根据组件名、属性意图和项目 token 输出变量代码。
- 检查：读取文件和 token 定义，输出审计报告并按需修复。
- 不确定 token 时，优先说明需要确认的语义，而不是随意硬编码。
