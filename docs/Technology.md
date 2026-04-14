# Phase 1 实操文档

## 前置确认

开始之前确认本地环境：

```bash
node -v   # 需要 >= 18（sync 脚本用 ESM + fetch）
pnpm -v   # 推荐 pnpm，没有就 npm 也行
```

还需要一个 npm 账号（发布用）。没有就去 npmjs.com 注册，2 分钟的事。

---

## 第一步：初始化项目结构

```bash
mkdir taro-lucide && cd taro-lucide
git init
pnpm init
```

然后手动建好目录骨架，**不要用脚手架**，保持干净：

```bash
mkdir -p src scripts
touch src/index.ts src/iconStyle.ts scripts/sync.mjs
touch .gitignore .npmignore README.md
```

完成后结构如下：

```
taro-lucide/
├── src/
│   ├── index.ts          # 统一出口
│   ├── iconStyle.ts      # 核心函数
│   └── icons.ts          # 【自动生成，暂时不存在】
├── scripts/
│   └── sync.mjs          # 同步脚本
├── .gitignore
├── .npmignore
├── README.md
└── package.json
```

---

## 第二步：配置 package.json

用以下内容**完整替换**默认生成的 `package.json`：

```json
{
  "name": "taro-lucide",
  "version": "0.1.0",
  "description": "Lucide icons for Taro — framework-agnostic, multi-platform",
  "keywords": ["taro", "lucide", "icon", "miniprogram", "weapp"],
  "license": "ISC",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "files": ["dist"],
  "sideEffects": false,
  "scripts": {
    "sync": "node scripts/sync.mjs",
    "build": "tsup src/index.ts --format esm,cjs --dts --clean",
    "prepublishOnly": "pnpm run build"
  },
  "devDependencies": {}
}
```

**关键字段说明：**

- `sideEffects: false`：告诉打包工具这个库可以安全 tree-shaking
- `exports`：现代包的标准，同时支持 ESM 和 CJS
- `prepublishOnly`：每次 `npm publish` 前自动 build，防止发布旧产物

---

## 第三步：安装依赖

```bash
pnpm add -D tsup typescript lucide
```

- `tsup`：零配置打包工具，专为库设计，输出 ESM + CJS + .d.ts
- `lucide`：官方包，sync 脚本从它这里抠图标数据

安装完确认：

```bash
ls node_modules/lucide/dist/
# 应该能看到 lucide.js 或者 esm/ 目录
```

---

## 第四步：写 sync 脚本

这是整个 Phase 1 最关键的一步。`scripts/sync.mjs` 完整内容：

```js
// scripts/sync.mjs
import { createRequire } from 'module'
import { writeFileSync, mkdirSync } from 'fs'
import { join, dirname } from 'path'
import { fileURLToPath } from 'url'

const __dirname = dirname(fileURLToPath(import.meta.url))
const require = createRequire(import.meta.url)

// 从 lucide 包直接读取图标数据
const lucide = require('lucide')

// lucide 导出的每个图标是一个数组：[svgElementName, attributes, children]
// 我们只需要提取 path 数据，组装成 SVG 内部的 path 字符串
function extractPaths(iconData) {
  // iconData 结构示例：
  // ['svg', { ...svgAttrs }, [['path', { d: '...' }], ['circle', { cx: '...'}]]]
  const children = iconData[2]
  return children
    .map(([tag, attrs]) => {
      const attrStr = Object.entries(attrs)
        .map(([k, v]) => `${k}="${v}"`)
        .join(' ')
      return `<${tag} ${attrStr}/>`
    })
    .join('')
}

// 过滤出图标（lucide 导出里混有一些非图标的工具函数）
const iconEntries = Object.entries(lucide).filter(
  ([, value]) => Array.isArray(value) && value[0] === 'svg'
)

console.log(`Found ${iconEntries.length} icons`)

// 生成 icons.ts 内容
const lines = iconEntries.map(([name, data]) => {
  const paths = extractPaths(data)
  // 用 JSON.stringify 转义特殊字符，去掉首尾引号
  const escaped = JSON.stringify(paths).slice(1, -1)
  return `export const ${name} = "${escaped}"`
})

const output = [
  `// THIS FILE IS AUTO-GENERATED. DO NOT EDIT MANUALLY.`,
  `// Synced from lucide@${require('lucide/package.json').version}`,
  `// Run: pnpm sync`,
  ``,
  ...lines,
  ``
].join('\n')

const outPath = join(__dirname, '../src/icons.ts')
mkdirSync(dirname(outPath), { recursive: true })
writeFileSync(outPath, output, 'utf-8')

console.log(`✓ Generated src/icons.ts with ${iconEntries.length} icons`)
```

**⚠️ 潜在的坑：**

Lucide 不同版本的数据结构可能不一致。运行前先验证一下：

```bash
node -e "
const l = require('./node_modules/lucide/dist/lucide.cjs')
const keys = Object.keys(l).filter(k => Array.isArray(l[k]))
console.log('sample key:', keys[0])
console.log('sample value:', JSON.stringify(l[keys[0]]).slice(0, 100))
"
```

预期输出类似：

```
sample key: House
sample value: ["svg",{"xmlns":"http://www.w3.org/2000/svg",...},[["path",{"d":"M15 21v-8..."}]]]
```

如果结构对不上，说明 lucide 版本的导出格式变了，需要调整 `extractPaths` 函数。

---

## 第五步：运行 sync 脚本

```bash
pnpm sync
```

预期输出：

```
Found 1534 icons
✓ Generated src/icons.ts with 1534 icons
```

验证生成结果：

```bash
head -10 src/icons.ts
```

预期输出：

```ts
// THIS FILE IS AUTO-GENERATED. DO NOT EDIT MANUALLY.
// Synced from lucide@0.x.x
// Run: pnpm sync

export const House = "<path d=\"M15 21v-8a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v8\"/>..."
export const Sword = "..."
```

**⚠️ 注意：** Lucide 的图标名是大驼峰（`House`、`ArrowLeft`），这是故意的，和 Lucide 官方保持一致，避免用户迁移时有心智负担。

---

## 第六步：写 iconStyle 函数

`src/iconStyle.ts`：

```ts
export interface IconStyleOptions {
  size?: string
  strokeWidth?: number
  strokeLinecap?: 'round' | 'square' | 'butt'
  strokeLinejoin?: 'round' | 'miter' | 'bevel'
}

/**
 * 生成可直接挂到 Taro View 上的 background-image 样式对象
 * @param iconPaths - 从 taro-lucide 导入的图标 path 数据
 * @param color     - 描边颜色，十六进制或任意 CSS 颜色值
 * @param options   - 可选配置
 */
export function iconStyle(
  iconPaths: string,
  color: string,
  options: IconStyleOptions | string = {}
) {
  // 兼容旧的第三个参数直接传 size 字符串的写法
  const opts: IconStyleOptions =
    typeof options === 'string' ? { size: options } : options

  const {
    size = '1.5rem',
    strokeWidth = 2,
    strokeLinecap = 'round',
    strokeLinejoin = 'round',
  } = opts

  const svg = [
    `<svg xmlns="http://www.w3.org/2000/svg"`,
    ` width="24" height="24" viewBox="0 0 24 24"`,
    ` fill="none"`,
    ` stroke="${color}"`,
    ` stroke-width="${strokeWidth}"`,
    ` stroke-linecap="${strokeLinecap}"`,
    ` stroke-linejoin="${strokeLinejoin}"`,
    `>${iconPaths}</svg>`,
  ].join('')

  return {
    backgroundImage: `url("data:image/svg+xml,${encodeURIComponent(svg)}")`,
    backgroundSize: 'contain',
    backgroundRepeat: 'no-repeat',
    backgroundPosition: 'center',
    width: size,
    height: size,
    display: 'block',
  }
}
```

---

## 第七步：写出口文件

`src/index.ts`：

```ts
export { iconStyle } from './iconStyle'
export * from './icons'
```

就这两行。`export *` 配合 `sideEffects: false`，打包工具会自动 tree-shaking，用户只引入哪几个图标，就只打包哪几个。

---

## 第八步：配置 TypeScript

根目录创建 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "declaration": true,
    "strict": true,
    "skipLibCheck": true,
    "outDir": "dist"
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist", "scripts"]
}
```

---

## 第九步：配置忽略文件

`.gitignore`：

```
node_modules/
dist/
```

`.npmignore`（控制发布到 npm 的内容，**只发 dist 和必要文件**）：

```
src/
scripts/
node_modules/
*.log
.gitignore
tsconfig.json
```

**⚠️ 常见坑：** 如果不配 `.npmignore`，npm 会把整个项目发上去包括 `src/icons.ts`（几百KB），显得很不专业。配了之后只发 `dist/` 目录，干净。

---

## 第十步：构建

```bash
pnpm build
```

预期输出：

```
dist/index.js    # ESM
dist/index.cjs   # CJS
dist/index.d.ts  # 类型声明
```

验证 tree-shaking 是否正常，检查 `dist/index.js` 开头几行能看到一堆具名 export 即可：

```bash
head -5 dist/index.js
# export const House = "..."
# export const ArrowLeft = "..."
```

---

## 第十一步：本地验证

发布前在本地跑通一次。创建一个临时测试文件（不用加进项目，测完删掉）：

```bash
node --input-type=module << 'EOF'
import { iconStyle, House } from './dist/index.js'
const style = iconStyle(House, '#333333')
console.log(JSON.stringify(style, null, 2))
EOF
```

预期输出：

```json
{
  "backgroundImage": "url(\"data:image/svg+xml,...\")",
  "backgroundSize": "contain",
  "backgroundRepeat": "no-repeat",
  "backgroundPosition": "center",
  "width": "1.5rem",
  "height": "1.5rem",
  "display": "block"
}
```

---

## 第十二步：发布

```bash
npm login
# 输入账号密码，登录成功后：

npm publish --access public
```

**⚠️ 发布前的三个检查：**

1. 包名没被占用：先去 npmjs.com 搜一下 `taro-lucide`
2. 版本号对的上：`package.json` 里是 `0.1.0`
3. 发布内容确认：`npm pack --dry-run` 可以预览会发哪些文件，确认只有 `dist/` 相关内容

`npm pack --dry-run` 预期输出类似：

```
npm notice === Tarball Contents ===
npm notice 2.3MB dist/index.js
npm notice 1.1MB dist/index.cjs
npm notice 45kB  dist/index.d.ts
npm notice 1.2kB README.md
npm notice 782B  package.json
```

---

## 在 Taro 项目中使用

发布后，在任意 Taro 项目里：

```bash
pnpm add taro-lucide
```

Vue3 项目：

```vue
<template>
  <view :style="iconStyle(House, '#333', '2rem')" />
</template>

<script setup lang="ts">
import { House } from 'taro-lucide'
import { iconStyle } from 'taro-lucide'
</script>
```

React 项目：

```tsx
import { House } from 'taro-lucide'
import { iconStyle } from 'taro-lucide'

export default function App() {
  return <View style={iconStyle(House, '#333', '2rem')} />
}
```

---

## 完整执行顺序速查

```bash
mkdir taro-lucide && cd taro-lucide
git init && pnpm init
mkdir -p src scripts
# 按上面各步骤写入文件内容...
pnpm add -D tsup typescript lucide
pnpm sync          # 生成 src/icons.ts
pnpm build         # 生成 dist/
npm pack --dry-run # 检查发布内容
npm login
npm publish --access public
```

Phase 1 到这里结束。npm 上有包，Taro 项目里能 `pnpm add` 能用，可以叫别人来试用了。