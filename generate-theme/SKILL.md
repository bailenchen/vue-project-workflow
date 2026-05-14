---
name: generate-theme
description: 为 Vue 项目生成主题 SCSS/CSS token 文件，并按项目已有入口接入。用户要求生成品牌主题、语义变量、浅色/暗色主题、主题 class 挂载或 App 入口引入时调用。
metadata:
  applyTo: "**/*.{scss,css,vue,ts}"
---

# Vue 主题文件生成技能

本 Skill 用于为 Vue 项目生成主题 token 文件，并按现有主题体系接入。默认不假设固定路径、固定 token 前缀或固定挂载选择器。

## 前置探测

生成前先确认：

1. 主题文件位置：`src/styles/themes`、`src/theme`、`src/assets/styles`、`packages/theme` 等。
2. token 形式：CSS 自定义属性、SCSS 变量、Sass map、JSON token、Tailwind/UnoCSS config。
3. token 前缀：如 `--app-*`、`--brand-*`、`--ui-*`，或项目已有组件库前缀。
4. 挂载方式：`:root`、`html[data-theme="x"]`、`.theme-x`、`body.theme-x`、组件库 portal 容器等。
5. 接入口：`src/App.vue`、`src/main.ts`、全局样式入口、Nuxt config、VitePress theme。
6. 主题数量：单主题、light/dark 双主题、多品牌主题。
7. 是否需要修改入口文件：只有用户要求或项目现有模式需要时才接入。

## 输出策略

优先沿用项目已有主题结构。无约定时推荐：

```text
src/styles/themes/
└── <theme-name>.scss
```

主题文件使用 CSS 自定义属性，挂载到主题选择器：

```scss
:root,
[data-theme='theme-name'] {
  --app-color-primary: #1c64fd;
  --app-color-danger: #f14646;
  --app-color-success: #12b886;
  --app-color-warning: #f57f00;
  --app-color-text: #1d1f29;
  --app-color-text-secondary: #4e5369;
  --app-color-border: #e5e6eb;
  --app-color-surface: #ffffff;
  --app-color-background: #f7f8fa;
}
```

如果项目使用 mixin 或 class 挂载，按现有主题文件格式输出，不强行替换。

## Token 分类建议

无项目清单时，主题至少覆盖：

- Brand：primary、secondary、accent。
- Status：success、warning、danger、info。
- Text：main、secondary、muted、disabled、inverse。
- Surface：background、surface、overlay、elevated。
- Border：default、strong、subtle。
- Interaction：hover、active、focus、selected。
- Radius、spacing、shadow、opacity：仅在项目主题体系已有这些维度时生成。

不要为了“完整”生成项目不会消费的 token。组件库项目可按现有组件变量清单补齐。

## 生成步骤

### 1. 确定主题需求

确认：

- 主题名称。
- 品牌色和整体风格。
- 是否生成 dark theme。
- 是否复用现有语义 token 名。
- 是否需要兼容组件库 portal、弹层容器或 iframe。

### 2. 生成主题文件

通用 CSS 变量模板：

```scss
/* <theme description> semantic tokens */
:root,
[data-theme='<theme-name>'] {
  --app-color-primary: #1c64fd;
  --app-color-primary-hover: #4480ff;
  --app-color-primary-active: #164ed1;

  --app-color-danger: #f14646;
  --app-color-success: #12b886;
  --app-color-warning: #f57f00;

  --app-color-text: #1d1f29;
  --app-color-text-secondary: #4e5369;
  --app-color-text-disabled: #c9cbd4;

  --app-color-surface: #ffffff;
  --app-color-background: #f7f8fa;
  --app-color-border: #e5e6eb;
}
```

通用 light/dark 模板：

```scss
:root,
[data-theme='light'] {
  --app-color-text: #1d1f29;
  --app-color-surface: #ffffff;
  --app-color-background: #f7f8fa;
}

[data-theme='dark'] {
  --app-color-text: #f2f3f5;
  --app-color-surface: #1f2329;
  --app-color-background: #111318;
}
```

按项目替换 `--app-*` 前缀和挂载选择器。

### 3. 接入入口

只按项目现有入口接入：

- 全局 SCSS 入口：新增 `@use './themes/<theme-name>.scss';`。
- `App.vue` 样式入口：已有全局样式在此维护时追加 `@use`。
- `main.ts`：项目通过 `import './styles/theme.css'` 接入时追加 import。
- Nuxt/VitePress：在对应 config 或 theme entry 中接入。

不要破坏已有主题顺序和覆盖关系。

### 4. 验证

生成后检查：

- 主题文件路径符合项目约定。
- token 前缀、命名层级和挂载选择器与项目一致。
- 没有引用不存在的 token 或 Sass 变量。
- 入口文件只做必要引入，不重复写挂载选择器。
- light/dark 或多品牌主题之间 token 集合一致。
- 可运行项目的 lint、类型检查、样式构建或 dev server 验证。

## 注意事项

- 不默认生成 dark theme，除非用户要求或项目已有 light/dark 成对结构。
- 不默认修改应用入口，除非用户要求或项目约定要求。
- 不默认创建新的 token 前缀；优先沿用项目已有前缀。
- token 值应使用真实色值、尺寸或引用已有基础 token；不要互相循环引用。
- 对缺失的品牌规范先给出可调整的合理默认值，并标注假设。
