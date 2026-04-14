# taro-lucide 企划书

## 项目定位

Lucide 图标在 Taro 多端生态的官方级适配层。核心价值：零配置、框架无关、多端一致、自动跟随 Lucide 发版。最终目标：以此为敲门砖，贡献进 Taro 官方生态。

---

## Phase 1 · MVP 验证版

**目标：能用，能发布，能证明这条路走得通。**
预计工时：一个下午（3~5 小时）

### 做什么

从 Lucide 官方 npm 包（`lucide` 或 `@lucide/lab`）中，用一个 Node 脚本一次性把所有图标的 path 数据抠出来，生成一个静态的 `icons.ts` 文件。然后把你现有的 `iconStyle` 函数稍作改造，打包发布到 npm。

### 交付物清单

- `scripts/sync.mjs`：手动执行一次，生成 `src/icons.ts`
- `src/icons.ts`：自动生成，内容是 1000+ 个具名导出的 path 字符串
- `src/iconStyle.ts`：接收 path 字符串而非图标名，框架无关
- `src/index.ts`：统一出口
- `package.json`：配置好 ESM/CJS 双出口，sideEffects: false 确保 tree-shaking 生效
- 发布到 npm，包名 `taro-lucide`

### 用法形态

```ts
import { House, Sword } from 'taro-lucide'
import { iconStyle } from 'taro-lucide'

const style = iconStyle(House, '#ffffff', '1.5rem')
```

### 局限性（已知，Phase 2 解决）

- 图标版本和 Lucide 的同步需要手动执行脚本
- 没有 TypeScript 的图标名补全提示（只有值，没有类型收窄）
- 没有任何文档和 README
- 没有测试

---

## Phase 2 · 工程化版

**目标：自动化、类型安全、有文档、可以正式对外推广。**
预计工时：1~2 周

### 做什么

三件事并行推进：自动化同步流程、完善类型系统、补齐文档。

### 自动化同步

搭建 GitHub Actions workflow，监听 Lucide 官方仓库的 release 事件（通过定时轮询或 webhook）。触发后自动执行：拉取新版 Lucide → 跑 sync 脚本重新生成 `icons.ts` → 更新本库版本号（跟随 Lucide 版本） → 自动 commit 并发布到 npm。做到 Lucide 发版后 taro-lucide 在数分钟内跟进，维护成本归零。

### 类型系统完善

sync 脚本生成 `icons.ts` 的同时，生成一个 `IconName` 类型（所有图标名的字符串字面量联合类型）和一个 `icons` 对象（全量 map，供不在意体积的场景用）。让 IDE 对图标名有完整的自动补全。

### iconStyle 增强

在保持 API 不变的前提下，补充以下参数：`strokeWidth`（线宽，默认 2）、`strokeLinecap`、`strokeLinejoin`。这是为了让图标在不同设计规范下有调整空间，也是对齐 Lucide 自身的定制能力。

### 文档

一份完整的 README，包含：安装、基础用法、按需引入说明、全量引入说明、参数 API 表格、在 Vue3/React 项目中的完整使用示例、常见问题。同时搭建一个轻量的文档站（VitePress 或静态 HTML），展示所有图标的预览和对应的导入名。

### 交付物清单

- 完整 GitHub Actions CI/CD 流程
- 类型完善的 `IconName` 联合类型
- 增强后的 `iconStyle` 函数（支持 strokeWidth 等参数）
- 完整 README + 图标预览文档站
- 单元测试覆盖核心函数

---

## Phase 3 · 生态融合版

**目标：达到可以向 Taro 官方提 PR 或正式提案的质量标准，同时覆盖更多端和更多使用场景。**
预计工时：1~2 个月（视社区反馈迭代）

### 做什么

四个方向同步推进。

### 方向一：动态颜色方案

Phase 1/2 中颜色硬编码进 SVG 是核心缺陷。Phase 3 要提供一个可选的替代渲染路径：对于支持内联 SVG 的端（H5），提供 `iconSvg()` 函数返回 SVG 字符串，配合 Taro 的 `RichText` 或自定义渲染组件，实现颜色响应 CSS 变量，从而支持 dark mode 和主题系统。background-image 方案作为小程序环境的 fallback 保留，两套方案共存，用户根据目标端自行选择，或由运行时环境自动判断。

### 方向二：可选组件层

为有需求的用户提供框架相关的组件封装，作为独立的子包发布：`taro-lucide-vue` 和 `taro-lucide-react`。核心包保持框架无关不变。组件 API 对齐 lucide-react / lucide-vue-next 的习惯，降低从 Web 迁移到 Taro 的学习成本。

### 方向三：多端适配矩阵验证

建立覆盖 H5、微信小程序、支付宝小程序、抖音小程序的自动化渲染测试。确保每一个端上 iconStyle 生成的图标表现完全一致，把兼容性矩阵作为公开的质量承诺写进文档。

### 方向四：进入官方生态

整理上述所有工作，以以下形式向 Taro 社区推进：在 Taro 官方 GitHub 提 issue 发起讨论，提交 RFC 说明设计决策，争取进入 `@tarojs` 命名空间或官方推荐生态列表。同时联系 Lucide 官方，在其文档中增加 Taro 的使用说明，形成双向背书。

### 交付物清单

- `taro-lucide-vue` 和 `taro-lucide-react` 子包
- `iconSvg()` 函数及 H5 动态颜色方案
- 多端兼容性测试矩阵
- Taro 官方 RFC 提案文档
- Lucide 官方文档的 Taro 使用章节（PR 形式提交）

---

## 三阶段总览

| | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| 核心目标 | 能用能发布 | 自动化+文档 | 生态融合 |
| 工时 | 一个下午 | 1~2 周 | 1~2 个月 |
| 图标同步 | 手动跑脚本 | GitHub Actions 全自动 | 同 Phase 2 |
| 颜色方案 | 硬编码 | 硬编码+参数扩展 | 支持动态颜色/主题 |
| 框架支持 | 函数，框架无关 | 同 Phase 1 | 新增可选组件子包 |
| 文档 | 无 | README + 预览站 | Lucide 官方文档收录 |
| 官方生态 | 无 | 无 | 提 RFC，争取收录 |

Phase 1 结束你就有一个真实可用、发布在 npm 上的库。Phase 2 结束你有一个值得对外推广的工程化项目。Phase 3 结束，这件事就从「个人项目」变成了「Taro 生态基础设施」。