# Incremark

> [!IMPORTANT]
> **本仓库已归档。Incremark 的开发和维护已迁至 [@quirekit/incremark](https://github.com/quirekit/quirekit/tree/main/packages/incremark)。**
>
> **This repository is archived. Development and maintenance continue in [@quirekit/incremark](https://github.com/quirekit/quirekit/tree/main/packages/incremark).**

| 简体中文 | English |
| --- | --- |
| 旧版按块解析流式 Markdown，通常只重新解析末尾。链接定义在后文才出现时，旧版有时会把链接加在错误的文字上。 | The original parser split streaming Markdown into blocks and usually reparsed only the end. When a link definition arrived later, the parser could turn the wrong words into a link. |
| 我们已基于 **Lezer** 全面重写增量解析引擎。新版根据语法上下文重新解析受影响的内容，复用未受影响的语法树片段。 | We rebuilt the incremental parser around **Lezer**. It uses the surrounding syntax to reparse affected passages and reuse unchanged parts of the syntax tree. |
| 新版 API 与旧版不同。下方折叠的安装命令、示例和性能数据仅适用于旧版。 | The API has changed. The installation commands, examples, and benchmarks in the sections below apply only to the archived version. |
| [新版文档](https://markdown.quirekit.com/) · [Vue 快速开始](https://markdown.quirekit.com/guide/getting-started/) · [React 接入](https://markdown.quirekit.com/guide/react/) · [新旧方案对比](https://markdown.quirekit.com/guide/comparison/) · [反馈问题](https://github.com/quirekit/quirekit/issues) | [Docs](https://markdown.quirekit.com/en/) · [Vue quick start](https://markdown.quirekit.com/en/guide/getting-started/) · [React guide](https://markdown.quirekit.com/en/guide/react/) · [Parser comparison](https://markdown.quirekit.com/en/guide/comparison/) · [Report an issue](https://github.com/quirekit/quirekit/issues) |

<details>
<summary><strong>旧版完整说明（简体中文）</strong></summary>

增量式 Markdown 解析器，专为 AI 流式输出设计。

[![npm version](https://img.shields.io/npm/v/@incremark/core)](https://www.npmjs.com/package/@incremark/core)
[![license](https://img.shields.io/npm/l/@incremark/core)](./LICENSE)

📖 [文档](https://www.incremark.com/) | 🎮 [Vue Demo](https://vue.incremark.com/) | ⚛️ [React Demo](https://react.incremark.com/)

## 为什么选择 Incremark？

传统 Markdown 解析器每次收到新内容都会**重新解析整个文档**，导致 O(n²) 的复杂度。Incremark 的增量解析实现了 O(n) —— 文档越大，优势越明显：

| 文件 | 行数 | Incremark | Streamdown | markstream | ant-design-x |
|------|------|-----------|------------|------------|--------------|
| concepts.md | 91 | 12.0 ms | 50.5 ms (**4.2x**) | 381.9 ms (**31.9x**) | 53.6 ms (**4.5x**) |
| comparison.md | 109 | 20.5 ms | 74.0 ms (**3.6x**) | 552.2 ms (**26.9x**) | 85.2 ms (**4.1x**) |
| complex-html.md | 147 | 9.0 ms | 58.8 ms (**6.6x**) | 279.3 ms (**31.1x**) | 57.2 ms (**6.4x**) |
| OPTIMIZATION_SUMMARY.md | 391 | 19.1 ms | 208.4 ms (**10.9x**) | 980.6 ms (**51.3x**) | 217.8 ms (**11.4x**) |
| test-md-01.md | 916 | 87.7 ms | 1441.1 ms (**16.4x**) | 5754.7 ms (**65.6x**) | 1656.9 ms (**18.9x**) |
| **总计 (38个文件)** | **6484** | **519.4 ms** | **3190.3 ms** (**6.1x**) | **14683.9 ms** (**28.3x**) | **3728.6 ms** (**7.2x**) |

> 📊 基准测试: 38 个真实 Markdown 文件，共 128.55 KB。[查看完整结果 →](https://www.incremark.com/zh/advanced/engines)

## 包

| 包 | 说明 | 版本 |
|---|---|---|
| [@incremark/core](./packages/core) | 核心解析器 | ![npm](https://img.shields.io/npm/v/@incremark/core) |
| [@incremark/vue](./packages/vue) | Vue 3 集成 | ![npm](https://img.shields.io/npm/v/@incremark/vue) |
| [@incremark/react](./packages/react) | React 集成 | ![npm](https://img.shields.io/npm/v/@incremark/react) |
| [@incremark/devtools](./packages/devtools) | 开发者工具 | ![npm](https://img.shields.io/npm/v/@incremark/devtools) |

## 快速开始

### Vue

```bash
pnpm add @incremark/vue @incremark/theme
```

```vue
<script setup>
import { ref } from 'vue'
import { IncremarkContent } from '@incremark/vue'
import '@incremark/theme/styles.css'

const content = ref('')
const isFinished = ref(false)

async function handleAIStream(stream) {
  for await (const chunk of stream) {
    content.value += chunk
  }
  isFinished.value = true
}
</script>

<template>
  <IncremarkContent :content="content" :is-finished="isFinished" />
</template>
```

### React

```bash
pnpm add @incremark/react @incremark/theme
```

```tsx
import { useState } from 'react'
import { IncremarkContent } from '@incremark/react'
import '@incremark/theme/styles.css'

function App() {
  const [content, setContent] = useState('')
  const [isFinished, setIsFinished] = useState(false)

  async function handleAIStream(stream: ReadableStream) {
    const reader = stream.getReader()
    while (true) {
      const { done, value } = await reader.read()
      if (done) break
      setContent(prev => prev + new TextDecoder().decode(value))
    }
    setIsFinished(true)
  }

  return <IncremarkContent content={content} isFinished={isFinished} />
}
```

## 特性

- ⚡ **增量解析** - 只解析新增内容
- 🔄 **流式友好** - 支持逐字符/逐行输入
- 🎯 **边界检测** - 智能识别块边界
- 🔌 **框架无关** - 核心库可独立使用
- 📊 **DevTools** - 内置开发者工具
- 🎨 **可定制** - 支持自定义渲染组件
- 📐 **扩展支持** - GFM、数学公式、Mermaid 等

## 开发

```bash
# 安装依赖
pnpm install

# 启动开发
pnpm dev

# 运行 Vue 示例
pnpm example:vue

# 运行 React 示例
pnpm example:react

# 启动文档
pnpm docs

# 运行测试
pnpm test

# 构建
pnpm build
```

## 路线图

- [ ] 🔧 DevTools Svelte 重构
- [ ] 🎨 主题包分离
- [ ] 🟠 Svelte / ⚡ Solid 支持
- [ ] 💭 AI 场景增强 (thinking block, tool call, 引用标注)

[查看完整路线图 →](https://www.incremark.com/zh/roadmap)

## 文档

完整文档请访问：[https://www.incremark.com/](https://www.incremark.com/)

## 在线演示

- 🎮 [Vue Demo](https://vue.incremark.com/) - Vue 3 集成示例
- ⚛️ [React Demo](https://react.incremark.com/) - React 集成示例

## License

MIT

</details>

<details>
<summary><strong>Archived documentation (English)</strong></summary>

Incremental Markdown parser designed for AI streaming output.

[![npm version](https://img.shields.io/npm/v/@incremark/core)](https://www.npmjs.com/package/@incremark/core)
[![license](https://img.shields.io/npm/l/@incremark/core)](./LICENSE)

📖 [Documentation](https://www.incremark.com/en/) | 🎮 [Vue Demo](https://vue.incremark.com/) | ⚛️ [React Demo](https://react.incremark.com/)

## Why Incremark?

Traditional Markdown parsers **re-parse the entire document** on every new chunk, leading to O(n²) complexity. Incremark's incremental parsing achieves O(n) — the larger the document, the more pronounced the advantage:

| File | Lines | Incremark | Streamdown | markstream | ant-design-x |
|------|-------|-----------|------------|------------|--------------|
| concepts.md | 91 | 12.0 ms | 50.5 ms (**4.2x**) | 381.9 ms (**31.9x**) | 53.6 ms (**4.5x**) |
| comparison.md | 109 | 20.5 ms | 74.0 ms (**3.6x**) | 552.2 ms (**26.9x**) | 85.2 ms (**4.1x**) |
| complex-html.md | 147 | 9.0 ms | 58.8 ms (**6.6x**) | 279.3 ms (**31.1x**) | 57.2 ms (**6.4x**) |
| OPTIMIZATION_SUMMARY.md | 391 | 19.1 ms | 208.4 ms (**10.9x**) | 980.6 ms (**51.3x**) | 217.8 ms (**11.4x**) |
| test-md-01.md | 916 | 87.7 ms | 1441.1 ms (**16.4x**) | 5754.7 ms (**65.6x**) | 1656.9 ms (**18.9x**) |
| **Total (38 files)** | **6484** | **519.4 ms** | **3190.3 ms** (**6.1x**) | **14683.9 ms** (**28.3x**) | **3728.6 ms** (**7.2x**) |

> 📊 Benchmark: 38 real Markdown files, 128.55 KB total. [View full results →](https://www.incremark.com/advanced/engines)

## Packages

| Package | Description | Version |
|---------|-------------|---------|
| [@incremark/core](./packages/core) | Core parser | ![npm](https://img.shields.io/npm/v/@incremark/core) |
| [@incremark/vue](./packages/vue) | Vue 3 integration | ![npm](https://img.shields.io/npm/v/@incremark/vue) |
| [@incremark/react](./packages/react) | React integration | ![npm](https://img.shields.io/npm/v/@incremark/react) |
| [@incremark/devtools](./packages/devtools) | Developer tools | ![npm](https://img.shields.io/npm/v/@incremark/devtools) |

## Quick Start

### Vue

```bash
pnpm add @incremark/vue @incremark/theme
```

```vue
<script setup>
import { ref } from 'vue'
import { IncremarkContent } from '@incremark/vue'
import '@incremark/theme/styles.css'

const content = ref('')
const isFinished = ref(false)

async function handleAIStream(stream) {
  for await (const chunk of stream) {
    content.value += chunk
  }
  isFinished.value = true
}
</script>

<template>
  <IncremarkContent :content="content" :is-finished="isFinished" />
</template>
```

### React

```bash
pnpm add @incremark/react @incremark/theme
```

```tsx
import { useState } from 'react'
import { IncremarkContent } from '@incremark/react'
import '@incremark/theme/styles.css'

function App() {
  const [content, setContent] = useState('')
  const [isFinished, setIsFinished] = useState(false)

  async function handleAIStream(stream: ReadableStream) {
    const reader = stream.getReader()
    while (true) {
      const { done, value } = await reader.read()
      if (done) break
      setContent(prev => prev + new TextDecoder().decode(value))
    }
    setIsFinished(true)
  }

  return <IncremarkContent content={content} isFinished={isFinished} />
}
```

## Features

- ⚡ **Incremental Parsing** - Only parse new content
- 🔄 **Streaming Friendly** - Supports char-by-char/line-by-line input
- 🎯 **Boundary Detection** - Smart block boundary recognition
- 🔌 **Framework Agnostic** - Core library works independently
- 📊 **DevTools** - Built-in developer tools
- 🎨 **Customizable** - Support for custom render components
- 📐 **Extension Support** - GFM, Math formulas, Mermaid, etc.

## Development

```bash
# Install dependencies
pnpm install

# Start development
pnpm dev

# Run Vue example
pnpm example:vue

# Run React example
pnpm example:react

# Start documentation
pnpm docs

# Run tests
pnpm test

# Build
pnpm build
```

## Roadmap

- [ ] 🔧 DevTools Svelte Rewrite
- [ ] 🎨 Theme Package Separation
- [ ] 🟠 Svelte / ⚡ Solid Support
- [ ] 💭 AI Scenarios (thinking block, tool call, citations)

[View full roadmap →](https://www.incremark.com/roadmap.html)

## Documentation

Full documentation available at: [https://www.incremark.com/](https://www.incremark.com/)

## Live Demos

- 🎮 [Vue Demo](https://vue.incremark.com/) - Vue 3 integration example
- ⚛️ [React Demo](https://react.incremark.com/) - React integration example

## License

MIT

</details>

[English README](./README.en.md)
