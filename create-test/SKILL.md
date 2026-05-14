---
name: create-test
description: 为 Vue 组件创建或补齐单元测试的标准流程。用户要求新增组件测试、提高 props/events/slots/expose 覆盖、修复测试缺口时调用。
---

# 创建 Vue 组件测试技能

本 Skill 用于为 Vue 组件创建或补齐单元测试。默认优先使用项目已有测试框架和组织方式；常见组合是 `vitest` + `@vue/test-utils`。

## 前置探测

创建测试前先确认：

- 测试框架：Vitest、Jest、uTest、Cypress Component Testing、Playwright Component Testing。
- 测试位置：`tests/`、`__tests__/`、`src/**/*.spec.ts`、`src/**/*.test.ts`。
- 测试命名：`ComponentName.spec.ts`、`component-name.test.ts` 或同目录测试。
- 工具封装：是否有 `mountComponent`、全局插件、i18n、router、store、UI 框架 mock。
- 环境配置：jsdom、happy-dom、uni-app mock、Nuxt test utils 等。

如果项目已有同类组件测试，优先复制其模式。

## 测试范围

- 基本渲染：组件能挂载，关键 class/role/text 存在。
- Props：默认值、常见值、边界值和状态类。
- Events/Emits：交互是否触发事件，参数是否正确。
- Slots：默认插槽、具名插槽、作用域插槽。
- Expose/Methods：对外方法调用后的可观察效果。
- v-model：`modelValue` 与 `update:modelValue` 双向绑定。
- 样式入口：仅断言语义 class 或状态 class，不脆弱依赖完整 CSS。
- 异步：`nextTick`、Promise、timer 和网络 mock。

## 通用模板

按项目 import 路径调整：

```ts
import { mount } from '@vue/test-utils'
import { describe, expect, it, vi } from 'vitest'
import ComponentName from '@/components/component-name'

describe('ComponentName', () => {
  it('renders default slot', () => {
    const wrapper = mount(ComponentName, {
      slots: {
        default: 'Content'
      }
    })

    expect(wrapper.text()).toContain('Content')
  })

  it('applies disabled state', () => {
    const wrapper = mount(ComponentName, {
      props: {
        disabled: true
      }
    })

    expect(wrapper.classes()).toContain('is-disabled')
  })

  it('emits click when enabled', async () => {
    const wrapper = mount(ComponentName)

    await wrapper.trigger('click')

    expect(wrapper.emitted('click')).toHaveLength(1)
  })

  it('does not emit click when disabled', async () => {
    const wrapper = mount(ComponentName, {
      props: {
        disabled: true
      }
    })

    await wrapper.trigger('click')

    expect(wrapper.emitted('click')).toBeUndefined()
  })
})
```

## 编写步骤

1. 读取组件源码、类型定义和现有测试样例。
2. 列出组件 API：props、emits、slots、expose、v-model。
3. 选择最小但有价值的用例矩阵，避免只做快照。
4. 创建或更新测试文件，复用项目已有 mount helper 和 mock。
5. 对异步行为使用 `await nextTick()`、`flushPromises()` 或 fake timers。
6. 运行目标测试文件；必要时再运行相关测试集合。
7. 如果测试暴露组件真实 bug，先说明根因，再按用户目标修复。

## 最佳实践

- 断言用户可观察行为，少断言实现细节。
- 用明确的 `it` 描述表达场景和期望。
- 对 props 矩阵使用 `it.each` 或循环生成，但保持失败信息可读。
- mock 外部依赖时在 `afterEach` 或 `beforeEach` 清理。
- 对 Teleport、Transition、router、store、i18n 使用项目已有测试封装。
- 对浏览器 API 缺失问题，优先在测试 setup 中集中 mock，不在单测里重复散落。

## 验收清单

- 测试文件位置和命名符合项目约定。
- 核心 props/events/slots/expose 覆盖到位。
- 测试可稳定重复运行。
- 没有引入脆弱快照或过度实现细节断言。
- 已运行目标测试命令并记录结果；无法运行时说明原因。
