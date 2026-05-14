---
name: create-component
description: 在 Vue 项目中创建新组件骨架与必要导出或注册点。用户要求从零创建组件源码、补齐 props/types/style 结构、组件导出或全局类型声明时调用；不负责 Demo 页、测试和文档迁移。
---

# 创建 Vue 组件技能

本 Skill 用于在 Vue 项目中创建新的组件骨架。若任务同时涉及组件目录约定、命名、改动边界或验证收口，显式同时加载 `vue-component-baseline`；不要假设它会自动加载。

## 职责边界

- 负责组件源码目录、基础文件、类型定义、样式文件、导出入口和必要注册点。
- 不负责 Demo 或示例页编写，相关工作交给 `create-demo-page`。
- 不负责测试创建，相关工作交给 `create-test`。
- 不负责 Markdown 文档迁移或大规模文档编写，相关工作交给 `migrate-component-doc`。

## 前置探测

创建前先确认这些信息：

1. Vue 版本与写法：Vue 3、Vue 2、`<script setup>`、Options API、TS 或 JS。
2. 组件目录：查找 `src/components`、`components`、`packages/components`、`lib`、`src/uni_modules` 等已有结构。
3. 同类组件模式：是否使用 `index.vue`、`ComponentName.vue`、`types.ts`、`props.ts`、`style.scss`、`index.ts`。
4. 导出方式：是否有 `src/components/index.ts`、包入口、自动导入、全局注册或 `components.d.ts`。
5. 样式体系：`scoped`、CSS Modules、SCSS、Less、UnoCSS/Tailwind、Design Token 或 CSS 自定义属性。
6. 平台差异：如果是 uni-app、Nuxt、VitePress、组件库 monorepo，沿用对应目录和标签约定。

## 默认目录策略

优先级：

1. 用户指定路径。
2. 同类组件所在目录。
3. 项目已有组件导出入口对应的目录。
4. 无明显约定时使用 `src/components/<component-name>/`。

推荐通用结构：

```text
<component-name>/
├── index.vue
├── types.ts        # TS 项目且组件 API 较复杂时创建
├── style.scss      # 项目使用独立样式文件时创建
└── index.ts        # 组件库或统一导出模式需要时创建
```

如果项目已有更轻量的单文件模式，直接创建 `<ComponentName>.vue` 即可。

## 创建步骤

### 1. 规范名称

- 文件和目录优先沿用项目风格；无约定时目录使用 `kebab-case`。
- 组件 `name` 使用 `PascalCase`。
- CSS Block 名优先使用组件目录名，例如 `.user-card`。
- Props 类型名使用 `<ComponentName>Props`，暴露类型使用 `<ComponentName>Expose`。

### 2. 创建类型定义

TS 项目可在 `types.ts` 中集中定义：

```ts
export interface ComponentNameProps {
  modelValue?: string
  disabled?: boolean
}

export interface ComponentNameEmits {
  (event: 'update:modelValue', value: string): void
  (event: 'click', payload: MouseEvent): void
}

export interface ComponentNameExpose {
  focus: () => void
}
```

如果项目习惯把 props 写在 SFC 内，保持现有风格，不强制拆文件。

### 3. 创建组件文件

Vue 3 + TypeScript 的通用骨架：

```vue
<template>
  <div :class="rootClass" @click="handleClick">
    <slot />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import type { ComponentNameExpose, ComponentNameProps } from './types'

defineOptions({
  name: 'ComponentName'
})

const props = withDefaults(defineProps<ComponentNameProps>(), {
  modelValue: '',
  disabled: false
})

const emit = defineEmits<{
  'update:modelValue': [value: string]
  click: [payload: MouseEvent]
}>()

const rootClass = computed(() => [
  'component-name',
  {
    'is-disabled': props.disabled
  }
])

function handleClick(event: MouseEvent) {
  if (props.disabled) return
  emit('click', event)
}

defineExpose<ComponentNameExpose>({
  focus() {
    // Add focus behavior when the component has a focusable element.
  }
})
</script>

<style scoped lang="scss">
@use './style.scss';
</style>
```

按项目调整：

- 项目不用 TS：移除类型导入和泛型，保持运行时 props。
- 项目不用 `defineOptions`：保留普通 `<script>` 中的 `name`，或按项目配置处理。
- uni-app 项目：使用 `view`、`text` 等跨端标签，并沿用条件编译写法。
- Nuxt 项目：考虑自动导入和目录命名，不额外手动注册。
- 组件库项目：按既有 peer dependency、样式入口和导出模式补齐。

### 4. 创建样式

无项目约定时使用局部、清晰的 class：

```scss
.component-name {
  display: inline-flex;
  align-items: center;

  &.is-disabled {
    cursor: not-allowed;
    opacity: 0.6;
  }
}
```

如果项目已有 token，优先使用项目 token；如果没有，不要凭空发明一套变量系统。

### 5. 补齐导出或注册

只补项目已经存在的模式：

- 统一导出：更新 `src/components/index.ts`、`packages/components/index.ts` 或对应入口。
- 组件库入口：补 `export { default as ComponentName } from './component-name'`。
- 全局类型：项目已有 `components.d.ts` 或 `global-components.d.ts` 时补声明。
- 插件安装：项目已有 `install.ts` 或 `withInstall` 工具时按既有组件接入。
- 自动导入：如果由 Nuxt、unplugin-vue-components 等管理，不新增手动注册。

## 交付要求

- 组件结构与同项目已有组件一致。
- Props、Emits、Slots、Expose 的最小 API 明确且类型可推导。
- 样式命名不污染全局，且沿用项目样式体系。
- 必要导出或注册点已补齐。
- 不把 Demo、测试、文档强行塞入同一任务。
- 完成后至少运行一次当前项目可用的类型检查、lint、单测或局部构建；无法运行时说明原因。
