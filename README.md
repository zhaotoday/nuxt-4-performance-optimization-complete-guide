# **Nuxt 4 性能优化：2026 年打造更快速应用的完整指南**

在 2026 年优化你的 Nuxt 4 应用性能。学习渲染策略、缓存、打包优化、图像性能以及水合（Hydration）最佳实践。

作者：Michael Thiessen

---

**你的 Nuxt 4 应用足够快吗？**

简短回答：Nuxt 4 开箱即用就带来了显著的性能提升。但只有学会如何正确驾驭这些特性，才能区分出“好应用”和“极速应用”——老实说，没有什么比看着你的 Lighthouse 分数一路飙升到绿色更令人满足了。

本指南涵盖了你可以对 Nuxt 4 应用程序进行的最具影响力的优化。你将学习如何为每个页面选择合适的渲染策略、优化打包体积、实施缓存策略并减少水合开销。这些不是空泛的理论概念，而是你可以立即应用的实用技巧，让你的应用跑得更快。

在 2026 年，性能比以往任何时候都更重要。核心网页指标直接影响你的搜索排名，用户期望即时响应，而你的竞争对手已经在优化他们的应用了。让我们一起让你的应用更快吧。

> 本指南假设你已经熟悉 Vue 3 和 Nuxt 的基础知识（页面、组件、数据获取）。[如果你是 Nuxt 新手，建议先阅读官方教程。](https://masteringnuxt.com/)

---

## 目录

1. [Nuxt 4 在性能方面的新特性](#1-nuxt-4-在性能方面的新特性)
2. [选择合适的渲染策略](#2-选择合适的渲染策略)
3. [路由规则：页面级优化](#3-路由规则页面级优化)
4. [打包优化与代码分割](#4-打包优化与代码分割)
5. [Nitro 服务端缓存优化](#5-nitro-服务端缓存优化)
6. [图像优化](#6-图像优化)
7. [减少水合开销](#7-减少水合开销)

---

## 1. Nuxt 4 在性能方面的新特性

[Nuxt 4](https://nuxt.com/blog/v4) 于 2025 年中发布，是一个以稳定性为核心的版本。经过一年的生产环境验证，官方团队推出了一系列精心的性能改进，让你的应用无需额外工作就能跑得更快。但理解这些变化有助于你从这些新特性中榨取每一分速度。

### 1.1 优化的目录结构

新的 [`app/` 目录](https://masteringnuxt.com/blog/complete-guide-how-to-upgrade-to-nuxt-4) 是 Nuxt 4 中最大的结构性变化。所有应用程序代码现在都存放在这个专用目录中，与根级文件（如 `node_modules/`、`.git/` 和 `server/`）隔离开来。如果你更喜欢扁平结构，它仍然可以工作，但 `app/` 目录现在是新的默认选项。

```
nuxt-4-app/
  app/
    components/
    pages/
    layouts/
    composables/
  server/
  nuxt.config.ts
```

这有什么意义？Vite 的文件监听器现在可以专注于更小范围的文件，让你在开发过程中获得更快的热模块替换体验。这一改进在 Windows 和 Linux 系统上尤其明显——这些系统上的文件监听历来慢得令人痛苦（如果你曾为一次热重载等过五秒钟，你就知道那有多折磨人）。

### 1.2 单例数据获取层

这是 Nuxt 4 中单个最具影响力的性能提升。所有使用相同 key 的 [`useFetch` 或 `useAsyncData`](https://masteringnuxt.com/blog/when-to-use-fetch-usefetch-or-useasyncdata-in-nuxt-a-comprehensive-guide) 调用现在共享相同的 data、error 和 status refs。但真正的改进来自于数据的存储方式。数据现在以 [`shallowRef`（浅层响应式引用）](https://masteringnuxt.com/blog/nuxts-data-layer-has-been-rewritten-5-new-features-you-need-to-know) 的形式返回，而不是深层响应式引用。

```js
// Nuxt 4 - 默认使用浅层响应式
const { data } = await useFetch('/api/products')
// 对于深层嵌套对象，性能更好
```

这大大减少了响应式开销，因为 Vue 不需要监视深层嵌套对象中的每一个属性。它只跟踪顶层引用——对于你只是用来展示的数据来说，这正是应有的行为。对于大多数 API 响应来说，这正是你想要的：你获取数据并展示它，很少会深度修改它。

当你确实需要深层响应式时（例如带有嵌套字段的表单、需要修改的复杂状态），你可以主动选择：

```js
// 当你需要深层响应式时：
const { data } = await useFetch('/api/user', { deep: true })
```

### 1.3 预渲染共享负载

Nuxt 4 会自动在预渲染页面之间共享负载（SSR 期间从服务端序列化到客户端的数据）。当同一页面上的多个组件使用 `useFetch` 或 `useAsyncData` 获取相同数据时，Nuxt 会在负载中对这些数据进行去重。对于预渲染站点，这种共享还能跨页面工作——只要它们获取的是相同的数据。

这消除了预渲染页面中的重复数据，让你获得更快的构建速度和更小的打包体积。这对于跨多页面共享数据的站点影响最大，比如带有分类列表的博客或带有产品目录的电商网站。如果你曾经预渲染过一个 500 页的博客，看着相同的导航数据被重复 500 次，你就会体会到这个优化的价值。

### 1.4 内置字体优化

新的 [`@nuxt/fonts`](https://fonts.nuxt.com/) 模块会自动自托管任何字体文件。不再需要向 Google Fonts 或其他 CDN 发起外部网络请求。Nuxt 会在构建时下载字体，并从你自己的域名为你提供。这既是隐私的胜利，也是性能的胜利：你消除了与第三方服务器的往返通信，字体加载更快，并且避免了无样式文本闪烁（Flash of Unstyled Text，FOUT）。

### 1.5 更好的 TypeScript 支持

Nuxt 4 为不同上下文使用独立的 TypeScript 项目。你的应用代码和服务端代码各自拥有独立的项目配置，为你提供更准确的类型推断和更快的语言服务器性能。这是一个间接的性能收益：你可以在类型错误变成运行时错误之前更早地捕获它们。

现在你已经了解了 Nuxt 4 免费为你提供的一切，接下来让我们看看如何通过为每个页面选择正确的渲染策略来进行进一步优化。

---

## 2. 选择合适的渲染策略

Nuxt 4 支持多种渲染策略：SSR、SSG、ISR、SWR、CSR……（没错，就像字母汤一样）。为每个页面选择合适的策略可以带来巨大的性能提升。你甚至可以使用[混合渲染](https://masteringnuxt.com/blog/what-is-universal-rendering)在单个应用内混合使用多种策略。

### 2.1 SSR（服务端渲染）

这是 Nuxt 的默认模式，称为[通用渲染](https://masteringnuxt.com/blog/what-is-universal-rendering)。服务端在每个请求上渲染 HTML，浏览器接收完整渲染的内容并立即显示，然后 Vue.js 介入来[水合](https://masteringnuxt.com/blog/understand-nuxt-hydration-by-building-usestate-from-scratch)页面（将事件监听器和响应式附加到静态 HTML 上），使其具有交互性。

```js
// nuxt.config.ts
export default defineNuxtConfig({
  ssr: true, // 这是默认值
})
```

**优点**：用户立即看到内容，搜索引擎可以爬取完整渲染的 HTML，即使 JavaScript 加载失败页面也能正常工作。

**权衡**：每个请求都需要服务端处理，需要考虑服务端/浏览器的兼容性，首字节时间比静态托管更高。

**使用场景**：需要实时数据、个性化内容或频繁更新的 SEO 关键页面。

### 2.2 SSG（静态站点生成）

[静态站点生成](https://masteringnuxt.com/blog/nuxt-server-side-rendering-vs-pre-rendering)在构建时预渲染所有页面。你生成静态 HTML 文件并将其部署到 CDN。当用户请求页面时，他们立即获得预渲染的 HTML，然后 Vue.js 进行水合以增加交互性。

```bash
# 在构建时生成静态文件
pnpm dlx nuxi generate
```

**优点**：最大性能——无需服务端处理，文件可以托管在全球边缘节点，可以处理无限的流量峰值。

**缺点**：内容在构建时固化，更改需要重新构建整个站点，构建时间随站点规模增长。

**使用场景**：博客、文档、营销站点以及任何不频繁变化的内容。

### 2.3 ISR（增量静态再生）

ISR 将静态性能与自动更新相结合。页面在构建时或按需初始生成，并以 TTL（生存时间）缓存在 CDN 上。当 TTL 过期时，页面在后台重新生成，同时提供过时内容。

```js
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/blog/**': { isr: 3600 },   // 1 小时
    '/products/**': { isr: 300 } // 5 分钟
  }
})
```

**优点**：获得 CDN 缓存的静态性能，同时内容保持新鲜。无需全站重建。

**注意**：ISR 仅在特定平台上获得原生支持（Vercel 和 Netlify 集成最佳），需要 CDN 进行正确测试，缓存失效可能比较复杂。

**使用场景**：电商产品页面、偶尔更新的博客文章、定期变化的内容。

### 2.4 SWR（Stale-While-Revalidate，过期时重新验证）

SWR 是 ISR 的扩展，增加了服务端缓存，无需 CDN 支持。第一个请求生成并缓存页面，后续请求提供缓存的版本。当 TTL 过期时，立即提供过时内容，同时在后台生成新版本。

```js
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/api/**': { swr: 60 } // 1 分钟缓存
  }
})
```

**优点**：始终获得即时响应，用户从不等待重新生成，适用于任何托管环境（无需 CDN）。

**权衡**：用户可能看到略微过时的数据，需要缓存失效策略，缓存数据驻留在你的服务器上。

**使用场景**：API 响应、仪表盘数据、任何可以接受轻微过期的内容。

### 2.5 CSR（客户端渲染）

客户端渲染完全在浏览器中进行。服务端发送一个包含 JavaScript 打包文件的基本 HTML 外壳，下载并执行后，Vue.js 在浏览器中渲染整个应用程序。

```js
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/admin/**': { ssr: false }
  }
})
```

**优点**：简化部署（无需服务端渲染基础设施），立即获得完整的 JavaScript 访问权限，服务端只提供静态文件。

**缺点**：搜索引擎可能无法索引 JavaScript 渲染的内容，用户在 JavaScript 加载完成前看到空白页面。

**使用场景**：管理后台、内部工具、需要登录的 SaaS 应用。

### 2.6 混合渲染实战

你可以为每个路由混合搭配策略。这意味着你的营销页面可以静态生成以获得最大速度，同时你的仪表盘使用 SSR 获取新鲜数据，而管理后台则完全跳过服务端渲染（反正没人会通过搜索引擎找到它）。这就是 Nuxt 4 真正闪耀的地方。

```js
export default defineNuxtConfig({
  routeRules: {
    // 营销页面：静态
    '/': { prerender: true },
    '/features': { prerender: true },
    '/pricing': { prerender: true },
    
    // 博客：ISR 搭配 CDN 缓存
    '/blog/**': { isr: 3600 },
    
    // 产品：SWR 中等时长缓存
    '/products/**': { swr: 1800 },
    
    // 管理后台：仅客户端渲染
    '/admin/**': { ssr: false }
  }
})
```

你的营销页面从 CDN 瞬间加载，博客文章每小时更新，产品页面保持相对新鲜，管理后台也不会浪费宝贵的服务端计算资源去做永远不会出现在搜索结果中的 SSR。

---

## 3. 路由规则：页面级优化

[路由规则](https://nuxt.com/docs/api/nuxt-config#routerules) 让你对每个页面进行精细控制：缓存行为、自定义头部、重定向等。它是 Nuxt 4 中最强大的优化工具。

### 3.1 缓存配置

你可以控制每个路由的缓存行为。

```js
export default defineNuxtConfig({
  routeRules: {
    '/api/posts': {
      cache: {
        maxAge: 300,         // 5 分钟新鲜期
        staleMaxAge: 3600,   // 1 小时过期后提供过时内容
        swr: true,
        name: 'posts-cache'
      }
    }
  }
})
```

- `maxAge`：设置缓存保持新鲜的时间。
- `staleMaxAge`：决定在重新生成期间可以提供过期内容多长时间（因为提供略微过时的内容几乎总是比让用户等待更好）。
- `name`：帮助你在调试时识别缓存。

### 3.2 自定义头部

为特定路由设置自定义头部。

```js
export default defineNuxtConfig({
  routeRules: {
    '/api/**': {
      cors: true,
      headers: {
        'Cache-Control': 'public, max-age=3600'
      }
    }
  }
})
```

这对于跨域配置、安全头部或与默认设置不同的缓存控制指令非常有用。

### 3.3 服务端重定向

在路由规则级别的重定向发生在服务端。

```js
export default defineNuxtConfig({
  routeRules: {
    '/old-blog/**': {
      redirect: {
        to: '/blog',
        statusCode: 301
      }
    }
  }
})
```

服务端重定向比客户端重定向更快，因为用户永远不会下载旧页面，而且搜索引擎会正确更新其索引。

### 3.4 页面内路由规则

你还可以直接在页面文件中设置路由规则。首先，启用实验性功能：

```js
// nuxt.config.ts
export default defineNuxtConfig({
  experimental: {
    inlineRouteRules: true
  }
})
```

然后在你的页面中使用 [`defineRouteRules`](https://nuxt.com/docs/api/utils/define-route-rules)：

```vue
<script setup>
defineRouteRules({
  swr: 3600 // 缓存 1 小时
})
</script>

<template>
  <h1>{{ post.title }}</h1>
</template>
```

这样可以将你的缓存策略保留在需要它的组件附近。你可以一目了然地看到每个页面是如何优化的，而不必翻遍 `nuxt.config` 来回忆哪些缓存规则应用于何处。

### 3.5 路由规则最佳实践

- **从保守的 TTL 开始，逐步增加**：你随时可以把缓存时间调长，但如果一开始设置得过于激进，用户会抱怨看不到更新，而你还得手忙脚乱地想办法清除 CDN 上的缓存。
- **谨慎使用通配符**：它们会匹配该路径下的所有路由。测试你的规则是否按预期应用到正确的路由上。
- **文档化你的策略**：添加注释解释为什么选择特定的 TTL，这能帮助未来的你（和你的团队）理解决策背后的原因。
- **在生产环境中测试**：ISR 需要 CDN 才能正常工作，本地测试无法给你准确的结果。

---

## 4. 打包优化与代码分割

更小的打包文件下载更快、解析更快、执行也更快。这会直接影响可交互时间，是[水合性能](https://masteringnuxt.com/blog/understand-nuxt-hydration-by-building-usestate-from-scratch)中最具影响力的优化之一。

### 4.1 分析你的打包文件

从查看你的打包文件中到底藏着什么开始。Nuxt 提供了一个内置的分析工具：

```bash
pnpm dlx nuxi analyze
```

这会打开一个打包文件的可视化图表，其中大块代表大型模块，清楚地显示哪些内容在最终打包文件中占用了空间。寻找可以懒加载的大型依赖、不需要立即加载的组件，以及可以共享的重复代码。

### 4.2 懒加载组件

对于不需要在初始渲染时加载的组件，可以添加 [`Lazy` 前缀](https://masteringnuxt.com/blog/controlling-when-components-are-loaded-in-nuxt)。

```vue
<LazyModal>
  <button>打开弹窗</button>
</LazyModal>
```

Modal 组件只在用户点击按钮时才会下载。在此之前，它根本不在打包文件中。

**推荐懒加载的内容**：弹窗、对话框、首屏以下的内容、重型组件（如图表、编辑器、地图），以及任何需要用户交互才能触发的组件。

### 4.3 动态导入

对于有条件使用的重型库，使用[动态导入](https://vite.dev/guide/features#dynamic-import)。

```js
export const useHeavyLibrary = async () => {
  // 仅在调用时加载
  const { default: HeavyLib } = await import('heavy-library')
  return new HeavyLib()
}
```

然后你可以在组件中使用这个可组合函数：

```vue
<script setup>
const processData = async () => {
  const library = await useHeavyLibrary()
  // 使用 library
}
</script>
```

库只在 `processData` 被调用时才下载。从不使用该功能的用户永远不会下载它——这正是应该的工作方式。为什么要因为只有 5% 用户会使用的功能而惩罚所有人呢？

### 4.4 可摇树优化的导入

导入特定函数而不是整个库。这有助于 Vite 的摇树优化（tree-shaking）功能消除未使用的代码。

```js
// ❌ 不好的做法：加载整个 lodash
import _ from 'lodash'

// ✅ 好的做法：只加载 debounce
import { debounce } from 'lodash-es'

// ✅ 更好的做法：更小巧的替代方案
import { debounce } from 'radash'
```

差异可能是惊人的。[Lodash 大约 70KB](https://bundlephobia.com/package/lodash@4.17.21)。仅从 `lodash-es` 导入 `debounce` 只有 [1.9KB](https://bundlephobia.com/package/lodash.debounce@4.0.8)。相同功能减少了 95% 的体积（你那些网络信号不稳定的移动端用户会感谢你的）。始终检查你的库是否支持摇树优化，尽可能使用 ES 模块版本。

### 4.5 将插件转换为可组合函数

如果你只在某些页面使用插件，将其转换为可组合函数：

```js
// ❌ 不好的做法：在每个页面都加载的插件
// plugins/analytics.ts
export default defineNuxtPlugin(() => {
  const analytics = initAnalytics()
  return { provide: { analytics } }
})
```

转换为可组合函数：

```js
// ✅ 好的做法：只在使用时加载的可组合函数
// composables/useAnalytics.ts
export const useAnalytics = () => {
  const analytics = useState('analytics', () => initAnalytics())
  return analytics
}
```

现在 analytics 只在调用 `useAnalytics()` 的页面上加载。你的仪表盘用户不会再下载他们永远不会执行的 analytics 代码。

对于无法转换的仅浏览器使用的库，使用 `.client.ts` 后缀将其完全排除在 SSR 之外。

更小的打包文件意味着更快的下载和更快速的水合。现在让我们来看看服务端的缓存。

---

## 5. Nitro 服务端缓存优化

服务端缓存可以减少数据库查询、降低 API 成本并加快响应时间。[Nitro](https://nitro.build/)（Nuxt 的服务端引擎，负责处理 SSR、API 路由和缓存）在 Nuxt 4 中内置了强大的[缓存工具](https://nitro.build/guide/cache)。一旦你开始使用它们，你会惊讶自己以前是怎么过来的。

### 5.1 使用 cachedEventHandler

用 `cachedEventHandler` 包装昂贵的 API 处理程序。

```js
export default cachedEventHandler(async (event) => {
  // 昂贵的操作
  const posts = await $fetch('https://api.example.com/posts')
  return {
    posts,
    timestamp: new Date().toISOString()
  }
}, {
  maxAge: 60 * 60, // 缓存 1 小时
  name: 'posts-cache'
})
```

第一个请求执行处理程序并缓存结果。在接下来的一个小时内，后续请求会立即获得缓存的响应，无需数据库查询或外部 API 调用。

### 5.2 动态缓存键

你也可以通过 `getKey` 选项使用自定义缓存键，按参数进行缓存。

```js
import { getRouterParam } from 'h3'

export default cachedEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  const post = await $fetch(`https://api.example.com/posts/${id}`)
  return post
}, {
  maxAge: 60 * 10, // 10 分钟
  getKey: (event) => `post-${getRouterParam(event, 'id')}`
})
```

每个文章 ID 获得自己的缓存条目。更新 ID 为 123 的文章不会使 ID 为 456 的缓存失效。

### 5.3 Stale-While-Revalidate 模式

这是最优雅的缓存策略。

```js
export default cachedEventHandler(async (event) => {
  const products = await db.query('SELECT * FROM products')
  return {
    products,
    generatedAt: new Date().toISOString()
  }
}, {
  maxAge: 60,                 // 缓存新鲜 1 分钟
  staleMaxAge: 60 * 60,      // 提供过期内容最多 1 小时
  swr: true                  // 启用后台重新验证
})
```

每个选项的含义如下：

- **maxAge**：缓存被视为新鲜的时间（1 分钟）。在此期间，提供缓存的响应，不进行重新验证。
- **staleMaxAge**：`maxAge` 过期后可以提供过期内容的时间（1 小时）。这设置了过期内容的上限。
- **swr**：启用后台重新验证。当为 `true` 时，立即提供过期内容，同时在后台生成新鲜内容。

时间线如下：

- **首次请求**：执行处理程序，缓存响应。
- **0-60 秒（新鲜期）**：所有请求立即获得缓存的响应，不进行重新验证。
- **60 秒至约 61 分钟（过期 + 重新验证中）**：立即提供缓存的响应，同时 Nitro 触发后台任务重新生成新鲜内容。重新生成完成后，下一个请求会获得新数据。
- **约 61 分钟后（完全过期）**：缓存太旧无法提供，请求必须等待新鲜内容。

如果没有 `swr: true`，过期内容仍然会被提供（直到 `staleMaxAge`），但不会有后台重新验证。用户必须在过期期结束后等待下一个请求的新鲜内容。

### 5.4 使用 cachedFunction

如果你有一个昂贵的操作需要在多个地方或跨多个处理程序运行，可以使用 `cachedFunction` 工具来缓存结果。

```js
export const getExpensiveData = cachedFunction(
  async (userId: string) => {
    console.log(`正在计算用户 ${userId} 的数据...`)
    return await performExpensiveCalculation(userId)
  },
  {
    maxAge: 60 * 60,
    getKey: (userId) => `expensive-${userId}`
  }
)
```

现在两个处理程序使用相同的缓存结果：

```js
export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  const data = await getExpensiveData(id) // 已缓存！
  return { dashboard: data }
})

export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  const data = await getExpensiveData(id) // 相同的缓存！
  return { report: data }
})
```

两个路由共享缓存，因此你每小时每个用户只执行一次昂贵的计算。你的 CPU 会感谢你，你的云账单也会感谢你。

---

## 6. 图像优化

优化图像是你可以做的最具视觉冲击力的优化之一。[`@nuxt/image`](https://image.nuxt.com/) 模块让这一切变得简单。

### 6.1 安装 @nuxt/image

```bash
pnpm dlx nuxi module add image
```

现在你可以使用 [`NuxtImg`](https://image.nuxt.com/components/nuxt-img) 和 [`NuxtPicture`](https://image.nuxt.com/components/nuxt-picture) 组件。

### 6.2 现代图像格式

WebP 和 AVIF 是获得小文件体积的最佳图像格式（它们的压缩效果优于 JPEG）。WebP 比 JPEG 小 25-35%，而 AVIF 通常比 JPEG 小 50%（在现代浏览器上）。自动格式转换需要兼容的图像提供商（如 Cloudinary、imgix 或 Vercel）或使用 [IPX](https://unjs.io/packages/ipx) 进行构建时处理。

```vue
<NuxtImg
  src="/hero.jpg"
  format="webp"
  alt="Hero image"
/>
```

图像会自动转换为 WebP。不支持 WebP 的浏览器会回退到原始格式。

### 6.3 自动格式选择

使用 `NuxtPicture` 进行自动格式选择：

```vue
<NuxtPicture
  src="/hero.jpg"
  alt="Hero image"
/>
```

这会生成包含多种格式的 `<picture>` 元素。浏览器会自动选择它们支持的最佳格式：现代浏览器获得 AVIF，稍旧的获得 WebP，古老的浏览器优雅地回退到经典的 JPEG。人人都有收获！

### 6.4 响应式图像

你也可以使用 `sizes` 属性自动生成多种尺寸。

```vue
<NuxtImg
  src="/hero.jpg"
  sizes="sm:100vw md:50vw lg:400px"
/>
```

这告诉浏览器：在小屏幕上使用全宽，中屏幕使用视口的一半，大屏幕上使用 400px。Nuxt Image 根据这些尺寸计算适当的图像宽度，并生成包含多个变体的 `srcset`。浏览器随后根据视口大小和设备像素比选择最佳图像。小屏幕获得小图像，大屏幕获得适当尺寸的图像。没有带宽浪费，使用按流量计费网络的用户也不会生气。

### 6.5 加载优先级

关键图像应该立即加载（它们通常是最大内容绘制元素）。

```vue
<NuxtImg
  src="/hero.jpg"
  loading="eager"
  fetchpriority="high"
  preload
/>
```

设置 `loading="eager"` 和 `fetchpriority="high"` 告诉浏览器优先处理此图像。`preload` 属性在文档头部添加一个预加载链接，使图像尽可能早地开始下载。

### 6.6 懒加载首屏以下图像

首屏以下的图像应该懒加载。

```vue
<NuxtImg
  src="/footer.jpg"
  loading="lazy"
/>
```

这个图像现在只会在即将进入视口时下载。这减少了初始页面体积，加快了首次加载速度。你的用户可能无论如何也不会滚动到每一个图像，为什么要提前加载所有这些数据呢？

### 6.7 图像预设

当你在多个组件中重复相同的图像配置时，预设可以让你定义一次并在各处复用。

```js
export default defineNuxtConfig({
  modules: ['@nuxt/image'],
  image: {
    presets: {
      avatar: {
        modifiers: {
          format: 'webp',
          width: 150,
          height: 150,
          fit: 'cover'
        }
      },
      hero: {
        modifiers: {
          format: 'webp',
          width: 1200,
          height: 600,
          quality: 90
        }
      }
    }
  }
})
```

现在你的组件保持简洁：

```vue
<NuxtImg preset="avatar" src="/user.jpg" />
```

一个属性代替了四个。预设会自动应用你所有的配置，如果你以后需要调整头像尺寸，只需在一个地方修改，而不需要在几十个组件中逐个寻找。图像优化完成！

---

## 7. 减少水合开销

[水合](https://masteringnuxt.com/blog/understand-nuxt-hydration-by-building-usestate-from-scratch)是指 Vue.js 接管服务端渲染的 HTML 的过程。服务端发送 HTML，JavaScript 下载，Vue.js 执行并附加事件监听器，页面变得可交互。这是服务端和客户端之间的一段微妙舞蹈，而当涉及的 JavaScript 太多时，这段舞蹈就会变得步履蹒跚。让我们来解决这个问题。

### 7.1 默认使用浅层响应式引用

这是 Nuxt 4 中最大的胜利。来自 `useFetch` 和 `useAsyncData` 的所有数据现在默认是 `shallowRef`。

```js
// Nuxt 4 默认行为
const { data } = await useFetch('/api/products')
// data 是 shallowRef - 仅顶层响应式
```

Shallow refs 不追踪嵌套属性，这使得它们对于复杂数据结构来说速度快得多。它们使用更少的内存并减少水合时间。

大多数 API 响应是不可变的：你获取数据并展示它，很少会修改嵌套属性。当你确实需要深层响应式时，你可以主动选择：

```js
// 当你需要深层响应式时（罕见情况）
const { data } = await useFetch('/api/user', { deep: true })
```

在以下情况下使用深层响应式：编辑嵌套字段的表单、需要修改的复杂状态，或者带有内联编辑的交互式数据表。但对于大多数数据来说，shallow refs 更快。

### 7.2 减少负载体积

你可以使用 `pick` 只从服务端响应中选择你需要的字段：

```js
// ❌ 不好的做法：获取所有字段
const { data: user } = await useFetch('/api/user')

// ✅ 好的做法：只获取你需要的内容
const { data: user } = await useFetch('/api/user', {
  pick: ['id', 'name', 'avatar']
})
```

用户对象可能有 20 个字段，但如果你只显示名字和头像，为什么还要传输其他 18 个字段呢？那些额外的字节在网络中传输，被浏览器解析，然后毫无理由地占用内存。更小的负载意味着更快的水合。

### 7.3 懒加载水合策略

并非所有内容都需要立即水合。首屏以下的内容（如轮播图、滑块和评论区）可以等到它们可见时再水合：

```vue
<LazyHydrate when="visible">
  <CommentsSection />
</LazyHydrate>
```

搜索界面、弹窗和下拉菜单不需要水合，直到用户实际与之交互：

```vue
<LazyHydrate when="interaction">
  <SearchInterface />
</LazyHydrate>
```

而非关键功能（如 analytics 分析工具和聊天小部件）可以在浏览器有空闲时间时再水合：

```vue
<LazyHydrate when="idle">
  <ChatWidget />
</LazyHydrate>
```

### 7.4 服务端组件（零水合）

[服务端组件](https://masteringnuxt.com/blog/exploring-server-components-in-nuxt)完全跳过水合过程。它们在服务端渲染并发送纯 HTML：没有 JavaScript，没有水合，零开销。

首先，启用实验性功能：

```js
export default defineNuxtConfig({
  experimental: {
    componentIslands: true // 也称为"岛屿"架构
  }
})
```

然后，为你只想在服务端渲染的任何组件添加 `.server.vue` 后缀：

```
components/
  BlogSidebar.server.vue
  NewsletterBox.server.vue
```

这是一个服务端组件的示例：

```vue
<template>
  <div>
    <h3>近期文章</h3>
    <ul>
      <li v-for="post in posts" :key="post.id">
        {{ post.title }}
      </li>
    </ul>
  </div>
</template>

<script setup>
const { data: posts } = await useFetch('/api/recent-posts')
</script>
```

在页面中使用它就像使用任何其他组件一样：

```vue
<template>
  <article>
    <h1>{{ post.title }}</h1>
    <div v-html="post.content" />
    <BlogSidebar />
  </article>
</template>
```

侧边栏在服务端渲染并发送静态 HTML，因此没有 JavaScript 被发送到客户端。页面水合更快，因为需要执行的 JavaScript 更少。

---

希望这篇指南能帮助你充分利用 Nuxt 4 的性能潜力。如需进一步了解完整的技术细节和更多进阶技巧，请访问原文：[masteringnuxt.com](https://masteringnuxt.com/blog/nuxt-4-performance-optimization-complete-guide-to-faster-apps-in-2026?friend=MOKKAPPS)
