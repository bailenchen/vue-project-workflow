---
name: create-demo-page
description: 为 Vue 组件创建或重构 Demo、示例页、playground、Storybook/VitePress 示例。用户要求新建演示、统一展示顺序、整理示例结构或把重复示例数据驱动化时调用；不用于组件源码骨架创建、单元测试补齐或 Markdown API 表结构迁移。
---

# Vue 组件演示页面编写技能

本 Skill 用于创建或重构 Vue 组件 Demo，输出可运行、可维护、能覆盖核心能力的示例结构。

## 职责边界

- 只负责 Demo、示例页、playground、Storybook/VitePress 示例和相关局部样式。
- 不负责组件源码 API 设计，除非 Demo 暴露出现有 API 缺口。
- 不负责 Markdown API 表结构迁移。
- 不负责纯文档 API 一致性审计。

## 何时协同其他 Skill

- 如果任务同时涉及组件目录约定、命名、改动边界或验证收口，显式同时加载 `vue-component-baseline`，不要假设它会自动加载。
- 如果任务还要求创建组件源码骨架，改用 `create-component` 联合处理。
- 如果任务还要求补齐测试，改用 `create-test` 联合处理。
- 如果任务还要求迁移文档结构或 API 表，改用 `migrate-component-doc` 联合处理。

## 何时使用

- 用户要求“给组件补一个 demo 页 / 示例页 / playground”。
- 用户要求“把文档示例顺序统一一下”。
- 用户要求“把重复示例改成数组驱动或 stories args”。
- 用户要求“补齐基础、状态、变体、事件等组件演示场景”。

## 何时不要使用

- 用户要求从零创建组件源码、导出入口或类型结构。
- 用户要求补齐单元测试。
- 用户要求迁移 Markdown API 表结构或只做文档一致性核对。

## 前置探测

先查看项目里同类 Demo：

- 示例位置：`src/pages`、`src/views`、`examples`、`playground`、`docs/examples`、`docs/components`、`.storybook`。
- 容器组件：如 `DemoBlock`、`ExampleSection`、VitePress code group、Storybook stories 等。
- 国际化：是否使用 `$t()`、`useI18n()`、静态中文/英文。
- 路由或索引：是否需要同步 `router`、sidebar、examples registry、Storybook export。
- 样式：是否使用 scoped SCSS、CSS Modules、utility class 或设计 token。

如果项目已经有同类组件 Demo，优先复用其组织方式。

## 目标输出

- 一个能直接运行或被文档系统引用的示例入口。
- 示例覆盖核心能力：基础用法、状态、变体、尺寸/样式、插槽、事件、异步或边界态。
- 重复矩阵使用数组 + `v-for` 或 stories args，避免复制粘贴。
- 示例文案和 class 命名与项目一致。

## 推荐组织顺序

无项目约定时按以下顺序组织：

1. 基础用法
2. 状态：disabled、loading、readonly、error 等
3. 变体：type、variant、theme、mode 等
4. 尺寸与布局
5. 内容形态：slot、icon、prefix/suffix、自定义渲染
6. 事件与交互
7. 边界与异步场景

项目已有固定 Demo 容器或章节命名时，按项目约定覆盖这份默认顺序。

## 编排规则

- 单一变量原则：一个示例块只突出一个核心变量。
- 对照原则：优先同屏展示“默认 vs 变化态”。
- 完整原则：关键能力至少包含正常态和边界态。
- 顺序稳定：同类枚举保持源码或文档中的声明顺序。
- 语义标题：标题直接说明当前演示变量，避免“示例一/示例二”。
- 可运行优先：Demo 代码不要依赖不存在的 API 或假数据结构。

## 通用模板

```vue
<template>
  <main class="component-demo">
    <section class="component-demo__section">
      <h2 class="component-demo__title">基础用法</h2>
      <ComponentName />
    </section>

    <section class="component-demo__section">
      <h2 class="component-demo__title">状态</h2>
      <ComponentName
        v-for="item in stateItems"
        :key="item.label"
        v-bind="item.props"
      >
        {{ item.label }}
      </ComponentName>
    </section>
  </main>
</template>

<script setup lang="ts">
import ComponentName from '@/components/component-name'

const stateItems = [
  { label: '默认', props: {} },
  { label: '禁用', props: { disabled: true } }
] as const
</script>
```

按项目调整：

- VitePress：可拆为 Markdown 示例块或 `demo.vue`。
- Storybook：用 `meta`、`args`、`render` 和多个 named stories 表达示例。
- Nuxt：沿用 pages/components 自动导入约定。
- uni-app：使用项目已有页面容器和跨端标签。

## 实施步骤

1. 盘点组件能力：props、slots、events、expose、状态、变体和边界条件。
2. 对照现有 Demo 规范确定目标文件和容器结构。
3. 编排示例分组，保持一个示例块一个核心变量。
4. 对重复示例做数据驱动，使用 `as const` 或明确类型保持推导稳定。
5. 收敛样式，避免大段内联 style。
6. 如项目需要路由、sidebar、registry 或 stories export，同步补齐。
7. 运行可用的类型检查、lint、文档构建或局部 dev 验证。

## 验收清单

- Demo 覆盖组件核心 API 和用户要求的场景。
- 示例均能追溯到真实组件能力。
- 重复矩阵已数据驱动化。
- 标题、文案、容器和样式沿用项目约定。
- 路由、sidebar、registry 或 stories 入口已按项目需要补齐。
- 当前文件无新增模板、脚本或样式语法错误。

## 示例触发语句

- “帮我给 Button 组件补一个 demo 页，包含基础、禁用和 loading”
- “把 Upload 的示例顺序统一一下，重复部分改成数据驱动”
- “给这个 Vue 组件补一个 Storybook 示例，不要动测试和文档表格”
