<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/cli-template

![npm version](https://img.shields.io/npm/v/@trapar-waves/cli-template)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/cli-template)
![License](https://img.shields.io/github/license/Trapar-waves/cli-template)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/cli-template)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/cli-template/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> TypeScript CLI 启动模板，集成 tsup、consola 与 picocolors——打包、日志与彩色输出开箱可用。

![CLI Template](../assets/readme/hero.svg)

![Features](../assets/readme/headers/cn/features.svg)

- **CLI工具链:** 集成`ts-node`（开发时直接执行TypeScript）和`tsup`（生产级构建），支持从调试到部署的完整工作流。
- **TypeScript支持:** 完整的TypeScript配置（包括`tsconfig.json`），带有类型检查和自动补全功能，确保代码可维护性。
- **结构化日志:** 通过`consola`实现分级日志（info/warn/error）、自定义格式化和上下文感知消息，提高调试效率。
- **数据解析:** 内置`destr`用于安全解析类JSON数据（如CLI参数、配置文件），防止`JSON.parse`抛出异常。
- **终端样式:** 使用轻量级`picocolors`提供跨平台终端颜色支持（160+颜色代码）和样式（粗体/下划线），增强CLI交互性。
- **代码质量:** 集成ESLint（基于`@antfu/eslint-config`）实现自动化代码风格检查、错误检测和最佳实践执行。
- **快速构建:** `tsup`默认配置支持ESM输出、源映射和类型声明生成，构建速度比传统工具快30%以上。

```
? Project name? › my-awesome-cli
my-awesome-cli
```

- **语言:** `TypeScript`：JavaScript的类型化超集，具有静态类型检查和现代语法。
- **构建工具:** `tsup`：基于esbuild的快速打包器，支持ESM、CommonJS和类型声明输出。
- **日志系统:** `consola`：具有分级消息、自定义主题和上下文支持的结构化日志库。
- **数据处理:** `destr`：用于类JSON字符串（如CLI参数）的安全解析器，防止`JSON.parse`错误。
- **终端样式:** `picocolors`：轻量级跨平台终端颜色库，支持160+颜色代码和样式（粗体/下划线）。
- **代码检查:** `ESLint` + `@antfu/eslint-config`：现代JavaScript/TypeScript检查规则，支持自动修复样式和错误问题。
- **包管理器:** `pnpm`：内容寻址包管理器，安装速度更快，磁盘占用更少（参见`pnpm-lock.yaml`）。

完整依赖列表参见[package.json](package.json)。

![Tech Stack](../assets/readme/headers/cn/tech-stack.svg)

- **语言：** `TypeScript`：带静态类型检查与现代语法的 JavaScript 类型超集。
- **构建工具：** `tsup`：基于 esbuild 的快速打包器，支持 ESM、CommonJS 与类型声明输出。
- **日志：** `consola`：支持分级消息、自定义主题与上下文的结构化日志库。
- **数据处理：** `destr`：安全解析 JSON 风格字符串（如 CLI 参数），避免 `JSON.parse` 异常。
- **终端样式：** `picocolors`：轻量跨平台终端颜色库，提供 160+ 颜色与样式（加粗/下划线）。
- **代码检查：** `ESLint` + `@antfu/eslint-config`：现代 JavaScript/TypeScript 规则，支持风格与错误的自动修复。
- **包管理器：** `pnpm`：内容寻址的包管理器，安装更快、占用磁盘更少（见 `pnpm-lock.yaml`）。

![Getting Started](../assets/readme/headers/cn/getting-started.svg)

按照以下说明在本地运行项目。

### 前提条件

确保已安装以下软件：

- Node.js (推荐 >= 18.x 版本)
- 包管理器 (npm, yarn 或 pnpm)

```bash
node -v
npm -v
```

### 安装步骤

使用 `create-trapar-waves` 脚手架创建新项目：

```bash
pnpm create trapar-waves
```

或者，如果您更喜欢手动设置模板：

1. 克隆仓库：
   ```bash
   git clone https://github.com/Trapar-waves/cli-template.git
   cd cli-template
   ```
2. 安装依赖：
   ```bash
   pnpm install
   # or
   npm install
   # or
   yarn install
   ```

### 开发

使用 `ts-node` 在开发模式下运行 CLI：

```bash
pnpm start
# or
npm run start
```

### 构建

使用 `tsup` 构建生产版本的 CLI：

```bash
pnpm build
# or
npm run build
```

这会将编译后的 JavaScript 输出到 `dist` 目录。

![Project Structure](../assets/readme/headers/cn/project-structure.svg)

```
├── bin/
│   └── run.ts         # CLI 入口
├── src/
│   ├── index.ts       # 入口文件
│   ├── logger.ts      # 基于 consola 的结构化日志
│   └── markdown.d.ts  # 类型声明
├── tsup.config.ts     # tsup 构建配置
├── tsconfig.json      # TypeScript 配置
├── eslint.config.mjs  # ESLint 配置
└── package.json       # 项目依赖与脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/cn/contributing.svg)

欢迎贡献，非常感谢您的支持！请按照以下步骤进行贡献：

1. Fork 本仓库
2. 创建功能分支（`git checkout -b feature/amazing-feature`）
3. 提交您的更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 打开Pull Request

请在提交前确保您的代码符合项目的 linting 规则，可以通过运行 `pnpm lint` 来检查。

![License](../assets/readme/headers/cn/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/cli-template
- **问题：** https://github.com/Trapar-waves/cli-template/issues
- **网站：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。