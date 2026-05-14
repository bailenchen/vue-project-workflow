---
name: vue-component-baseline
description: Vue 组件开发公共基线。仅在任务同时涉及组件源码、Demo、文档、测试中的多个区域，或需要统一目录结构、命名、事实来源、最小修改和验证收口时调用；不单独替代创建组件、创建 Demo、文档迁移或测试补齐等具体工作流。
---

# Vue 组件公共基线

本 Skill 提供 Vue 组件相关任务的共享规则，供“创建组件”“创建 Demo”“文档一致性核对”“文档迁移”“测试补齐”等 Skill 复用。

## 何时使用

- 任务同时涉及组件源码、Demo、文档、测试中的两个及以上区域。
- 需要判断“以什么为准”“改动范围到哪里为止”“最终如何验收”。
- 用户要求沿用当前 Vue 项目的组件结构、命名、样式或文档约定。

## 公共规则

### 1. 先探测项目约定

开始前先查看现有结构，而不是套用固定模板：

- 组件目录：常见为 `src/components/`、`components/`、`packages/components/`、`src/uni_modules/<lib>/components/`。
- 组件文件：可能是单文件组件 `*.vue`，也可能拆分为 `index.vue`、`types.ts`、`style.scss`。
- 文档目录：常见为 `docs/`、`docs/components/`、`src/docs/`、`examples/`。
- Demo 目录：常见为 `src/pages/`、`src/views/`、`src/examples/`、`playground/`、`docs/examples/`。
- 测试目录：常见为 `tests/`、`__tests__/`、`src/**/*.spec.ts`、`src/**/*.test.ts`。
- 样式系统：确认使用 CSS Modules、Scoped SCSS、UnoCSS/Tailwind、CSS 自定义属性、Design Token 或组件库变量。

如果项目已经有同类组件，优先复制其目录、命名、导出和测试组织方式。

### 2. 命名约定

- 组件目录和文件名优先沿用项目现有风格；无约定时使用 `kebab-case`。
- Vue 组件名使用 `PascalCase`，模板标签可按项目习惯使用 `PascalCase` 或 `kebab-case`。
- 变量、函数使用 `camelCase`。
- 类型、接口、组件实例类型使用 `PascalCase`。
- CSS class 命名优先沿用项目规范；无约定时使用 BEM 或语义化局部类名。

### 3. 事实来源

- 涉及 API 对齐时，以组件源码和类型定义为事实来源。
- 涉及 Demo 整理时，以现有 Demo、真实组件能力和用户给定场景为事实来源。
- 涉及文档迁移时，不凭空新增无法从源码或示例证明的能力。
- 涉及样式优化时，以项目已有设计 token 和视觉约定为事实来源。

### 4. 改动原则

- 优先最小修改，避免无关重排。
- 先保证真实、可验证，再考虑结构统一。
- 如果任务只要求核对，不额外做迁移或重构。
- 如果任务是迁移，先复用现有文档/Demo 规则，再补足缺口。
- 不把源码、Demo、测试、文档强行塞进一个 Skill；按职责组合使用。

### 5. 验证收口

- 至少对当前修改文件做一次可用验证：类型检查、单测、lint、构建、文档构建或局部诊断。
- 如果任务包含 Demo 或页面改动，确认无明显模板、脚本、样式语法错误。
- 如果任务包含组件源码改动，检查导出、注册、类型声明和测试影响。
- 如果无法运行验证，说明原因，并给出已做的静态检查。

## 适用边界

- 本 Skill 不直接替代具体工作流。
- 创建新组件时，配合 `create-component`。
- 创建或重构 Demo 时，配合 `create-demo-page`。
- 做纯 API 一致性核查时，配合 `check-doc-component-consistency`。
- 做 Markdown 文档迁移时，配合 `migrate-component-doc`。
- 补齐测试时，配合 `create-test`。
