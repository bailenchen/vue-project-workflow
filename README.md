# Vue Project Skills

本目录用于存放 Vue 项目的通用 Skills。

这些 Skills 的目标不是替代通用编码能力，而是把组件开发、文档维护、Demo 组织、测试补齐、样式变量、主题生成和页面样式优化等高频任务沉淀为稳定工作流。它们默认先读取当前项目约定，再按 Vue 通用模式执行，避免把某个组件库的路径、前缀或设计系统硬编码到流程里。

## 安装方式

推荐把整个仓库 clone 到 `~/.agents/skills` 下：

```bash
mkdir -p ~/.agents/skills
cd ~/.agents/skills
git clone https://github.com/bailenchen/vue-project-workflow.git
```

安装后目录结构应类似：

```text
~/.agents/skills/vue-project-workflow/
├── create-component/
│   └── SKILL.md
├── create-test/
│   └── SKILL.md
└── vue-component-baseline/
    └── SKILL.md
```

如果已经 clone 过，可以进入仓库后更新：

```bash
cd ~/.agents/skills/vue-project-workflow
git pull
```

新增或更新 Skill 后，建议开启一个新会话，确保运行环境重新读取可用 Skill 列表。

## 项目触发规则

安装技能包后，在使用这些 Skills 的项目 `AGENTS.md` 中加入最小触发规则即可。示例：

```markdown
## Skills

- vue-component-baseline：当任务同时涉及组件源码、Demo、文档、测试中的多个区域，或需要统一目录结构、命名、事实来源和验收方式时使用。
- create-component：从零创建 Vue 组件源码、补齐 props/types/style 结构、组件导出或全局类型声明时使用。
- create-demo-page：创建或重构组件 Demo、示例页、playground、Storybook/VitePress 示例时使用。
- check-doc-component-consistency：只核对 Vue 组件文档与源码 API 是否一致，并做最小修正时使用。
- migrate-component-doc：迁移 Vue 组件 Markdown 文档结构、Demo 章节、API 表或版本标记时使用。
- vue-comment：统一 Vue 组件源码中的 Props 注释、函数命名、类型说明或变量命名时使用。
- create-test：为 Vue 组件创建或补齐单元测试，提高 props/events/slots/expose 覆盖时使用。
- generate-scss-variables：为新组件或新特性生成 SCSS 变量，或检查变量命名、fallback、!default、token 使用时使用。
- generate-theme：生成品牌主题、语义变量、浅色/暗色主题、主题 class 挂载或 App 入口引入时使用。
- optimize-page-styles：优化 Vue 页面、示例页或 playground 样式，替换硬编码样式并整理 class 命名时使用。
```

每个 Skill 可以带 `agents/openai.yaml`，用于提供 UI 展示名、短描述和默认调用提示；真正决定触发条件的仍然是 `SKILL.md` frontmatter 中的 `name` 与 `description`。

## 设计目标

- 单一职责：每个 Skill 只负责一类工作流。
- 可组合：多个 Skill 可以围绕同一组件任务组合使用。
- 可迁移：路径、组件前缀、Demo 容器、样式 token 等均以当前项目现状为准。
- 可维护：共享规则尽量上收，避免在多个 Skill 中重复维护。
- 可发现：通过清晰 description 让 Agent 能正确命中对应 Skill。

## Skill 总览

| Skill                             | 主要职责                                                                          | 不负责                               |
| --------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------ |
| `vue-component-baseline`          | 提供 Vue 组件相关任务的公共基线：项目约定探测、命名、事实来源、最小修改、验证收口 | 不直接替代具体工作流                 |
| `create-component`                | 创建 Vue 组件骨架、基础文件、导出和必要类型                                       | Demo、测试、文档迁移                 |
| `create-demo-page`                | 创建或重构组件 Demo、示例页、playground 或文档示例                                | 文档表结构迁移、纯 API 审计          |
| `check-doc-component-consistency` | 核对组件文档与源码 API 是否一致，并做最小修正                                     | 文档结构迁移、Demo 重排、新规范升级  |
| `migrate-component-doc`           | 将组件 Markdown 文档迁移到新规范，包括表结构、Demo 章节顺序、版本标记             | 仅做一致性核查                       |
| `vue-comment`                     | 统一组件源码中的命名与注释规范                                                    | 组件骨架创建、Demo、文档迁移         |
| `create-test`                     | 为组件补充或创建单元测试                                                          | 组件源码骨架、文档迁移               |
| `generate-scss-variables`         | 生成或审计组件级 SCSS 变量定义                                                    | 旧设计系统迁移、主题生成             |
| `generate-theme`                  | 为 Vue 项目生成主题 token 文件，并按现有入口接入                                  | 组件级变量命名审计                   |
| `optimize-page-styles`            | 巡检并修复页面或示例页样式，替换硬编码值、收口 class 命名和主题适配               | 组件源码样式、业务逻辑改写、文档迁移 |

## 推荐使用方式

### 1. 新建组件

优先组合：

- `vue-component-baseline`
- `create-component`
- 按需追加 `vue-comment`
- 按需追加 `create-demo-page`
- 按需追加 `create-test`

### 2. 只检查文档是否写对

优先组合：

- `vue-component-baseline`
- `check-doc-component-consistency`

适用场景：

- props、events、slots、methods 是否与源码一致
- 默认值、命名、可选值是否准确
- 仅做最小修正，不改文档结构

### 3. 迁移旧文档到新规范

优先组合：

- `vue-component-baseline`
- `migrate-component-doc`

适用场景：

- 调整 Demo 章节顺序
- 合并 Attributes 或 Options 表列
- 迁移最低版本标记
- 对齐新文档结构

### 4. 重构组件 Demo

优先组合：

- `vue-component-baseline`
- `create-demo-page`

适用场景：

- 统一 Demo、示例页、playground 或 Storybook/VitePress 示例结构
- 调整展示顺序
- 把重复示例改为数据驱动

### 5. 调整源码注释或命名

优先组合：

- `vue-component-baseline`
- `vue-comment`

适用场景：

- Props 注释不规范
- 类型说明缺失
- 函数和变量命名不统一

### 6. 巡检和规范化页面样式

优先组合：

- `optimize-page-styles`

适用场景：

- 检查并修复 `src/pages`、`src/views`、`examples`、`playground` 等页面样式
- 将硬编码颜色、字号、间距、圆角替换为项目已有 token 或 CSS 变量
- 统一页面级 class 命名为 BEM
- 清理可由主题 token 接管的手写暗色模式覆盖
- 批量整理页面中的内联样式、局部演示区块样式和模板 class 对应关系

## 当前职责边界

为避免 Skill 相互覆盖，当前按以下规则区分：

- 只核对文档准确性，不做结构迁移：使用 `check-doc-component-consistency`
- 明确要求迁移文档结构或整理 Demo 章节：使用 `migrate-component-doc`
- 只改 Demo 页：使用 `create-demo-page`
- 只改源码注释和命名：使用 `vue-comment`
- 只建组件骨架：使用 `create-component`
- 只改页面文件样式与模板 class，同步做命名和 token 收口：使用 `optimize-page-styles`

## 维护约定

维护本目录中的 Skill 时，建议遵循以下规则：

1. 共享规则优先上收至 `vue-component-baseline`，不要在多个 Skill 中重复维护。
2. 每个 Skill 的 description 必须写清楚触发场景和排除场景，避免命中冲突。
3. 当两个 Skill 出现职责交叉时，优先收紧 description，而不是继续堆叠正文说明。
4. 示例触发语句要与 description 一致，不能把别的 Skill 的场景写回来。
5. 新增 Skill 前，先确认是否只是现有 Skill 的子场景；若是，优先补充现有 Skill 或公共基线。
6. 不在通用 Skill 中写死项目路径、组件前缀、token 前缀、Demo 容器或构建命令；除非明确标注为“示例”或“发现项目已有该约定时沿用”。

## 建议阅读顺序

如果是首次维护本目录，建议按以下顺序阅读：

1. `vue-component-baseline`
2. `create-component`
3. `create-demo-page`
4. `optimize-page-styles`
5. `check-doc-component-consistency`
6. `migrate-component-doc`
7. 其余辅助 Skill
