# Vue.js 源码仓库

这是 Vue.js 官方核心项目的完整源码仓库，包含了 Vue 3 核心库、编译器、运行时、响应式系统以及所有相关组件的源代码。

## 📦 项目概览

本项目是 Vue 3.5.30 的完整源码，采用 Monorepo 架构，包含以下主要部分：

### 核心运行时包（packages/）
- **vue** - Vue 的完整构建版本，包含运行时和编译器
- **@vue/runtime-core** - 平台无关的运行时核心，包含虚拟 DOM 渲染器、组件实现和 JavaScript API
- **@vue/runtime-dom** - 面向浏览器的运行时，包含原生 DOM API、属性、事件处理器等处理
- **@vue/runtime-test** - 轻量级测试运行时，使用纯 JavaScript 对象树进行测试
- **@vue/reactivity** - 响应式系统，可独立使用的框架无关响应式库
- **@vue/server-renderer** - 服务器端渲染包

### 编译器包
- **@vue/compiler-core** - 平台无关的编译器核心，包含可扩展的基础架构和平台无关插件
- **@vue/compiler-dom** - 针对浏览器的编译器，包含浏览器特定的插件
- **@vue/compiler-sfc** - 编译 Vue 单文件组件（.vue）的低级工具
- **@vue/compiler-ssr** - 生成针对服务器端渲染优化的渲染函数的编译器

### 工具与兼容性
- **@vue/shared** - 跨多个包共享的内部工具函数
- **@vue/vue-compat** - Vue 2 到 Vue 3 的兼容性构建

### 私有工具包（packages-private/）
- **dts-test** - 对生成的 .d.ts 类型声明文件的测试
- **sfc-playground** - SFC 游乐场（部署于 https://play.vuejs.org）
- **template-explorer** - 模板浏览器，用于调试编译器输出（部署于 https://template-explorer.vuejs.org）
- **vite-debug** - Vite 调试环境

## 🚀 快速开始

### 环境要求

- **Node.js**: >= 20.0.0
- **pnpm**: >= 10.31.0

### 安装依赖

```bash
cd core-main
pnpm install
```

### 构建

```bash
# 构建所有公开包
pnpm build

# 构建特定包（支持模糊匹配）
pnpm build runtime-core
pnpm build runtime --all

# 构建指定格式
pnpm build runtime-core -f global
pnpm build runtime-core -f esm-browser,cjs

# 构建 TypeScript 类型声明
pnpm build-dts
```

### 开发

```bash
# 开发模式（监听文件变化）
pnpm dev                    # 构建 vue（默认）
pnpm dev runtime-core     # 构建指定包

# SFC 游乐场（最快反馈循环）
pnpm dev-sfc

# ESM 开发模式
pnpm dev-esm

# 模板浏览器（调试编译器）
pnpm dev-compiler
```

### 测试

```bash
# 运行所有测试
pnpm test

# 运行单元测试
pnpm test-unit

# 运行端到端测试
pnpm test-e2e

# 运行类型测试
pnpm test-dts

# 测试覆盖率
pnpm test-coverage

# 运行性能测试
pnpm prebench
pnpm bench
```

### 代码质量

```bash
# 类型检查
pnpm check

# 代码检查
pnpm lint

# 代码格式化
pnpm format
pnpm format-check
```

### 包大小分析

```bash
# 分析所有包大小
pnpm size

# 全局构建大小
pnpm size-global

# ESM 运行时大小
pnpm size-esm-runtime

# ESM 包大小
pnpm size-esm
```

## 📚 版本信息

- **当前版本**: Vue 3.5.30
- **包管理器**: pnpm@10.31.0
- **开发语言**: TypeScript
- **主要特性**:
  - 完整的 TypeScript 支持
  - 组合式 API（Composition API）
  - 响应式系统
  - 单文件组件（SFC）
  - 服务器端渲染（SSR）
  - Tree-shaking 支持
  - 自定义渲染器支持

## 🏗️ 项目结构

```
core-main/
├── packages/              # 公开包
│   ├── vue/             # Vue 完整构建
│   ├── runtime-core/     # 运行时核心
│   ├── runtime-dom/      # 浏览器运行时
│   ├── runtime-test/     # 测试运行时
│   ├── reactivity/       # 响应式系统
│   ├── server-renderer/  # SSR 渲染器
│   ├── compiler-core/    # 编译器核心
│   ├── compiler-dom/     # DOM 编译器
│   ├── compiler-sfc/     # SFC 编译器
│   ├── compiler-ssr/     # SSR 编译器
│   ├── shared/           # 共享工具
│   └── vue-compat/       # Vue 2 兼容
├── packages-private/      # 私有工具包
│   ├── dts-test/        # 类型测试
│   ├── sfc-playground/  # SFC 游乐场
│   ├── template-explorer/ # 模板浏览器
│   └── vite-debug/       # Vite 调试
├── scripts/             # 构建和工具脚本
├── .github/             # GitHub 配置
└── changelogs/          # 更新日志
```

## 📖 构建格式

每个包支持多种构建格式：

- **global** - 全局变量构建（浏览器 `<script>` 标签）
- **esm-bundler** - ESM 构建（打包工具使用，如 Vite、Webpack）
- **esm-browser** - ESM 构建（直接浏览器使用）
- **esm-bundler-runtime** - 仅运行时 ESM 构建
- **esm-browser-runtime** - 仅运行时 ESM 浏览器构建
- **global-runtime** - 仅运行时全局构建
- **cjs** - CommonJS 构建（Node.js）

## 🔧 开发脚本

在根目录 `core-main/` 下可用的主要脚本：

### 构建相关
- `pnpm build` - 构建所有公开包
- `pnpm build-dts` - 构建类型声明
- `pnpm clean` - 清理构建产物

### 开发相关
- `pnpm dev` - 开发模式（监听变化）
- `pnpm dev-sfc` - 启动 SFC 游乐场
- `pnpm dev-esm` - ESM 开发模式
- `pnpm dev-compiler` - 模板浏览器

### 测试相关
- `pnpm test` - 运行所有测试
- `pnpm test-unit` - 单元测试
- `pnpm test-e2e` - 端到端测试
- `pnpm test-dts` - 类型测试
- `pnpm test-coverage` - 测试覆盖率
- `pnpm bench` - 性能测试

### 代码质量
- `pnpm check` - TypeScript 类型检查
- `pnpm lint` - ESLint 检查
- `pnpm format` - Prettier 格式化

## 🧪 测试

单元测试与源码同目录，位于每个包的 `__tests__` 目录中。

测试指南：
- 使用测试所需的最小 API
- 测试平台无关行为或底层虚拟 DOM 操作时，使用 `@vue/runtime-test`
- 仅在测试平台特定行为时使用平台特定的运行时

测试覆盖率持续部署于 https://coverage.vuejs.org

## 🔄 Git Hooks

项目使用 [simple-git-hooks](https://github.com/toplenboren/simple-git-hooks) 在每次提交时执行：

- 类型检查整个项目
- 使用 Prettier 自动格式化更改的文件
- 验证提交消息格式

## 📝 提交消息约定

提交消息必须遵循以下格式：

```
<type>(<scope>): <subject>

<body>

<footer>
```

**类型（type）**:
- `feat` - 新功能
- `fix` - Bug 修复
- `docs` - 文档更新
- `style` - 代码格式
- `refactor` - 重构
- `perf` - 性能优化
- `test` - 测试
- `chore` - 构建/工具

**作用域（scope）**: 可选，例如 `core`、`compiler`、`ssr`、`v-model` 等

**主题（subject）**: 使用祈使句、现在时，不超过 50 个字符

## 📚 文档

- [官方文档](https://vuejs.org/)
- [贡献指南](https://github.com/vuejs/core/blob/main/.github/contributing.md)
- [API 参考](https://vuejs.org/api/)
- [示例](https://play.vuejs.org/)
- [模板浏览器](https://template-explorer.vuejs.org/)

## 🛠️ 技术栈

- **开发语言**: TypeScript
- **构建工具**: Rollup、ESBuild
- **包管理**: pnpm Workspaces
- **测试框架**: Vitest
- **代码规范**: ESLint、Prettier
- **开发服务器**: Vite

## 📄 许可证

MIT License

Copyright (c) 2013-present, Yuxi (Evan) You

## 🤝 贡献

欢迎贡献！请阅读 [贡献指南](https://github.com/vuejs/core/blob/main/.github/contributing.md) 了解详情。

### 贡献类型

- **Bug 修复** - 修复已识别的 Bug
- **新功能** - 针对广泛适用的用例
- **杂项** - 拼写错误、注释改进、构建配置等

注意：我们不鼓励提交主要是风格性的代码重构。

## 🔗 相关链接

- [GitHub 仓库](https://github.com/vuejs/core)
- [问题追踪](https://github.com/vuejs/core/issues)
- [Vue.js 官网](https://vuejs.org/)
- [Vue 论坛](https://forum.vuejs.org/)
- [Vue 社区聊天](https://chat.vuejs.org/)
- [Vue 博客](https://blog.vuejs.org/)
- [Awesome Vue](https://github.com/vuejs/awesome-vue)
- [GitHub X](https://x.com/vuejs)
- [Bluesky](https://bsky.app/profile/vuejs.org)

## 💰 赞助

Vue.js 是一个 MIT 许可的开源项目，其持续开发完全由这些优秀的[赞助者](https://github.com/vuejs/core/blob/main/BACKERS.md)支持。如果您想加入他们，请考虑[赞助 Vue 的开发](https://vuejs.org/sponsor/)。

### 赞助方式

- [在 Patreon 上成为支持者或赞助者](https://www.patreon.com/evanyou)
- [在 OpenCollective 上成为支持者或赞助者](https://opencollective.com/vuejs)

### Patreon 和 OpenCollective 的区别

通过 Patreon 捐赠的资金直接用于支持 Evan You 全职从事 Vue.js 工作。通过 OpenCollective 捐赠的资金以透明的费用进行管理，将用于补偿核心团队成员的工作和社区活动的费用。在任一平台上捐赠，您的姓名/标志都会得到适当的认可和展示。