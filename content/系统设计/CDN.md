---
title: "内容分发网络 CDN"
aliases:
  - 内容分发网络
  - CDN
  - Content Delivery Network
  - 边缘服务器 Edge Server
  - 推送式 CDN Push CDN
  - 拉取式 CDN Pull CDN
  - 缓存控制 Cache-Control
tags:
  - System-Design
  - Caching
  - Interview-Prep
created: 2026-12-25
---
# 🌏 内容分发网络 CDN

> [!abstract] 一句话总结 One-line summary
> CDN 是分布在全球的一组**边缘缓存服务器**，把内容复制到离用户近的地方：主要目标是**降低延迟**，顺带减轻源站负载、节省带宽、提高可用性。
> A CDN is a worldwide group of **edge cache servers** that keeps copies of content close to users. The main goal is **lower latency**; it also offloads the origin, saves bandwidth and improves availability.

## 1. 太长不看 TL;DR

- 📍 **核心思想 Core idea:** 把内容放到离用户近的地方，物理距离短，往返时间就短。
  Put content close to users: shorter physical distance means a shorter round trip.
- 🧱 **适合的内容 What fits:** 静态资源最合适（图片、视频、CSS、JS、字体）；动态内容可以靠短 TTL 或边缘计算。
  Static assets fit best (images, video, CSS, JS, fonts); dynamic content needs short TTLs or edge compute.
- 📤 **推送式 Push:** 源站主动把内容上传到 CDN；适合内容少、变化慢、访问广的场景。
  The origin uploads content to the CDN ahead of time; good for small, slow-changing, widely requested content.
- 📥 **拉取式 Pull:** 第一次未命中时 CDN 回源拉取并缓存；适合内容多、长尾、按地区不同的场景。
  On the first miss the CDN fetches from the origin and caches it; good for large, long-tail, region-specific content.
- 🏷️ **缓存控制 Cache-Control:** 源站用 `Cache-Control` 头决定 CDN 能不能缓存、缓存多久。
  The origin's `Cache-Control` header decides whether the CDN may cache and for how long.
- 📏 **和水平扩展的区别 vs horizontal scaling:** 水平扩展提高**吞吐量**，CDN 主要降低**延迟**。
  Horizontal scaling raises **throughput**; a CDN mainly cuts **latency**.

## 2. 🎯 核心概念 Overview

| 术语 Term | 含义 Meaning |
| --- | --- |
| 源站 Origin | 内容的真实来源，代码部署在这里 The source of truth, where the code is deployed |
| 边缘服务器 Edge server | CDN 里靠近用户的缓存服务器 A CDN cache server close to users |
| 接入点 PoP (Point of Presence) | 一个城市或机房里的一组边缘服务器 A group of edge servers in one city or data center |
| 缓存命中率 Cache hit ratio | 由边缘直接返回的请求比例，越高越好 The share of requests served from the edge; higher is better |
| 回源 Origin fetch | 边缘未命中时去源站取数据 Fetching from the origin on an edge miss |

**带来的好处 Benefits:**

- ⚡ **低延迟 Lower latency:** 请求不用跨洋，例如纽约到伦敦往返约 70 ms，本地 PoP 只要几毫秒。
  Requests don't cross oceans; New York to London is about 70 ms round trip, a local PoP a few ms.
- 🧯 **减轻源站负载 Origin offload:** 大部分请求在边缘就结束了。
  Most requests end at the edge.
- 💸 **节省带宽 Bandwidth savings:** 长距离传输的数据变少，出口流量费用也更低。
  Less data travels long distances, and origin egress costs drop.
- 🛟 **冗余 Redundancy:** 一个 PoP 挂了，流量会被路由到下一个最近的 PoP。
  If one PoP fails, traffic is routed to the next closest one.
- 🛡️ **安全 Security:** CDN 挡在源站前面，可以吸收 DDoS 流量，也可以在边缘终止 TLS。
  The CDN sits in front of the origin, absorbing DDoS traffic and terminating TLS at the edge.

> [!example] 类比 Analogy
> 厄瓜多尔是香蕉出口大国，但我们不用飞去厄瓜多尔买香蕉，在本地超市就能买到。CDN 就是把内容“出口”到世界各地的“超市”。
> Ecuador exports huge numbers of bananas, but we don't fly to Ecuador to buy them; we buy them at the local store. A CDN "exports" content to "stores" around the world.

## 3. ⚙️ 请求怎么到达边缘 How Requests Reach the Edge

1. 用户请求 `cdn.example.com`，DNS 解析到 CDN（通常是一条 CNAME 记录）。
   The user requests `cdn.example.com`, and DNS resolves it to the CDN (usually through a CNAME record).
2. CDN 用 **GeoDNS** 或 **Anycast** 把用户路由到最近、最健康的 PoP。
   The CDN routes the user to the nearest healthy PoP with **GeoDNS** or **Anycast**.
3. 边缘命中就直接返回；未命中就回源，缓存后再返回。
   On a hit the edge responds directly; on a miss it fetches from the origin, caches the result and responds.

> [!tip] 分层缓存 Tiered caching
> 很多 CDN 在边缘和源站之间加一层**源站护盾 origin shield**：各地边缘未命中时先问这一层，而不是都去打源站。
> Many CDNs add an **origin shield** tier between the edges and the origin: edge misses go to the shield first instead of all hitting the origin.

## 4. 📤 推送式与拉取式 Push vs Pull CDN

### 4.1 推送式 Push CDN

源站一有新内容，就主动上传到 CDN。之后的请求几乎都会命中，因为内容已经在那里了（除非过期或被淘汰）。
When new content appears, the origin uploads it to the CDN. Later requests are almost all hits because the content is already there (unless it expired or was evicted).

- ✅ **优点 Pros:** 首次访问也快；回源流量少；内容所有者完全掌控上什么。
  Fast even on the first request; little origin traffic; the owner fully controls what goes up.
- ❌ **缺点 Cons:** 所有者要负责上传、更新和删除；内容在某地没人看就白白占用存储。
  The owner must upload, update and delete; content nobody requests in a region wastes storage.

### 4.2 拉取式 Pull CDN

和读穿透缓存一样（read-through）：先查边缘，未命中就回源取并缓存，供后续请求使用。
Works like a read-through cache: check the edge first; on a miss, fetch from the origin and cache it for later requests.

- ✅ **优点 Pros:** 几乎不用维护；只缓存真正被请求的内容，不同地区自然缓存不同的热门内容。
  Almost no upkeep; only requested content is cached, so each region naturally holds its own popular content.
- ❌ **缺点 Cons:** 每个 PoP 第一次请求都会慢（冷启动）；TTL 太短会频繁回源。
  The first request at each PoP is slow (a cold start); short TTLs cause frequent origin fetches.

| 维度 Aspect | 推送式 Push | 拉取式 Pull |
| --- | --- | --- |
| 谁触发 Trigger | 源站主动上传 The origin uploads | 用户请求触发 A user request |
| 首次访问 First request | 命中 Hit | 未命中，回源 Miss, origin fetch |
| 维护成本 Upkeep | 高，要自己同步 High, you sync it yourself | 低，自动 Low, automatic |
| 存储 Storage | 可能浪费在没人看的内容上 May waste space on unrequested content | 只存被请求的 Only what was requested |
| 适合 Best for | 内容少、更新少、访问广（大版本发布、热门视频） Small, rarely changing, widely requested content (big releases, popular videos) | 内容多、长尾、按地区不同（推特、电商图片） Large, long-tail, region-specific content (Twitter, e-commerce images) |

> [!note] 现实中 In practice
> 大多数网站用拉取式，因为配置简单。Netflix 的 Open Connect 是推送式的典型：在夜间低峰期把第二天可能热门的视频预先放到各地服务器上。
> Most sites use pull because it's simple to set up. Netflix's Open Connect is a classic push setup: during off-peak hours at night it preloads videos likely to be popular the next day onto servers worldwide.

## 5. 🏷️ 缓存控制与失效 Cache-Control and Invalidation

| 指令 Directive | 含义 Meaning |
| --- | --- |
| `public` | 共享缓存（CDN、代理）也可以缓存 Shared caches (CDNs, proxies) may cache it |
| `private` | 只有浏览器能缓存，CDN 不能（如个人页面） Only the browser may cache it, not a CDN (e.g., a personal page) |
| `no-store` | 谁都不能缓存（如银行数据） Nobody may cache it (e.g., banking data) |
| `no-cache` | 可以存，但每次使用前要向源站验证 May be stored, but must be revalidated with the origin before each use |
| `max-age=N` | 缓存 N 秒 Cache for N seconds |
| `s-maxage=N` | 只对共享缓存（CDN）生效的 max-age A max-age that applies only to shared caches (CDNs) |

内容更新后，边缘上的旧副本怎么办？
What happens to stale copies at the edge when content changes?

- ⏳ **等待过期 Wait for TTL:** 最简单，但用户会看到旧内容直到过期。
  Simplest, but users see old content until it expires.
- 🧹 **主动清除 Purge:** 调用 CDN 的 API 让边缘删除缓存；生效需要一点时间。
  Call the CDN's API to evict the cached copy; it takes a little time to spread.
- 🔖 **版本化文件名 Versioned filenames:** `app.3f9a1c.js` 这样带内容哈希的文件名，内容一变 URL 就变，可以放心设置一年的 `max-age`。最常用的做法。
  Filenames with a content hash such as `app.3f9a1c.js` change their URL when the content changes, so a one-year `max-age` is safe. The most common approach.

> [!important] 面试要点 Interview point
> 静态资源用版本化文件名加长 TTL；HTML 入口文件用短 TTL 或 `no-cache`，这样它总能引用到最新的资源文件名。
> Give static assets versioned filenames and long TTLs; give the HTML entry page a short TTL or `no-cache` so it always references the newest asset names.

## 6. ⚡ 动态内容与边缘计算 Dynamic Content and Edge Compute

传统 CDN 只缓存静态内容，应用代码留在源站。现在有几种方式处理动态内容：
Classic CDNs cache only static content and the application code stays on the origin. Today there are a few ways to handle dynamic content:

- **短 TTL 缓存 Short-TTL caching:** API 响应缓存几秒（微缓存），热点数据也能大幅减轻源站压力。
  Cache API responses for a few seconds (micro-caching); even that takes a lot of load off the origin for hot data.
- **边缘计算 Edge functions:** Cloudflare Workers、Lambda@Edge 等在边缘运行代码，可以按设备、地区、时间生成或改写响应。
  Cloudflare Workers, Lambda@Edge and similar run code at the edge, generating or rewriting responses by device, location or time.
- **不缓存也有用 Even uncached:** 用户和边缘的 TCP/TLS 握手更快，边缘到源站走长连接和优化过的骨干网。
  Users finish TCP/TLS handshakes with a nearby edge, and the edge reaches the origin over warm connections and an optimized backbone.

## 7. 📏 CDN 与水平扩展 CDN vs Horizontal Scaling

| 维度 Aspect | 水平扩展 Horizontal scaling | CDN |
| --- | --- | --- |
| 主要目标 Main goal | 提高吞吐量，处理更多请求 More throughput, handle more requests | 降低延迟，离用户更近 Lower latency, closer to users |
| 怎么做 How | 在负载均衡器后加服务器 Add servers behind a load balancer | 在全球各地缓存副本 Cache copies around the world |
| 放什么 What runs there | 完整的应用代码 The full application code | 主要是缓存的内容 Mostly cached content |
| 副作用 Side effect | 多台机器也带来冗余 More machines also add redundancy | 减轻源站负载，间接提高吞吐 Offloads the origin, indirectly raising throughput |

两者互补：CDN 挡住大部分静态请求，剩下的动态请求由水平扩展的应用服务器处理。
They complement each other: the CDN absorbs most static requests, and horizontally scaled app servers handle the dynamic rest.

> [!tip] Java 类比 Java analogy
> 拉取式 CDN 就像全球分布的 `Map.computeIfAbsent(url, this::fetchFromOrigin)`：没有就算一次存起来，之后直接读。推送式则像启动时预先 `put` 好所有条目。
> A pull CDN is like a globally distributed `Map.computeIfAbsent(url, this::fetchFromOrigin)`: compute once on a miss, then read it back. A push CDN is like `put`-ing every entry at startup.

## 8. ⚠️ 对课程原文的澄清 Clarifications to the Lesson Text

- **public 与 private 的含义 public vs private:** 原文说 `public` 表示“应该被 CDN 缓存”。准确地说，`public` 是**允许**共享缓存存储，缓存多久由 `max-age` / `s-maxage` 决定；`private` 是只允许浏览器缓存。完全不缓存用 `no-store`。
  The lesson says `public` means the content "should be cached by the CDN". More precisely, `public` **allows** shared caches to store it, and `max-age` / `s-maxage` set how long; `private` allows only the browser to cache it. To forbid caching entirely, use `no-store`.
- **推特的例子 The Twitter example:** 原文的 Apple 登录脚本其实是推特引用的**第三方** SDK，托管在 Apple 的 CDN 上，不是推特自己的 CDN。推特自己的静态资源走 `abs.twimg.com`、`pbs.twimg.com` 等域名。
  The Apple sign-in script in the lesson is a **third-party** SDK that Twitter includes, hosted on Apple's CDN, not Twitter's own CDN. Twitter's own static assets come from domains such as `abs.twimg.com` and `pbs.twimg.com`.
- **只能放静态内容 Static only:** 原文说 CDN 通常只能放静态内容、不能放应用代码。传统 CDN 是这样，但边缘函数可以在边缘运行代码，短 TTL 也能缓存动态 API 响应。
  The lesson says CDNs usually hold only static content and no application code. That's true of classic CDNs, but edge functions run code at the edge, and short TTLs can cache dynamic API responses.
- **推送时机 When push happens:** 原文说推送式会“立即推到所有缓存服务器”。实际上通常是上传到 CDN 的存储，再分发到各 PoP；是否推到每一个节点取决于服务商。
  The lesson says a push CDN sends content "immediately to all cache servers". In practice you usually upload to the CDN's storage, which then distributes it to PoPs; whether every node gets a copy depends on the provider.
- **视频网站适合推送式 Video sites suit push:** 不绝对。YouTube 这种海量长尾的平台主要靠拉取；推送适合可预测的热门内容（如 Netflix 预置热门剧集）。
  Not always. Huge long-tail platforms like YouTube rely mostly on pull; push fits predictable hits (like Netflix preloading popular shows).
- **缺少失效策略 Missing invalidation:** 原文没讲内容更新后怎么让边缘失效，而这是面试常问点：TTL、主动清除、版本化文件名（见第 5 节）。
  The lesson skips how to invalidate edge copies after an update, a common interview question: TTL, purge and versioned filenames (see section 5).

## 9. 🧩 复习题 Review Questions

**Q1.** 内容分发网络解决的主要问题是什么？和水平扩展有何不同？ What problem does a CDN mainly solve, and how does it differ from horizontal scaling?

> [!success]- 答案 Answer
> CDN 主要降低**延迟**：把内容放到离用户近的边缘服务器上。水平扩展主要提高**吞吐量**：加服务器处理更多请求。CDN 减轻源站负载，所以也间接提高了吞吐。
> A CDN mainly cuts **latency** by putting content on edge servers near users. Horizontal scaling mainly raises **throughput** by adding servers to handle more requests. A CDN offloads the origin, so it indirectly raises throughput too.

**Q2.** 推送式和拉取式 CDN 怎么选？ Push or pull CDN?

> [!success]- 答案 Answer
> 内容少、变化慢、各地都要看的（如大版本安装包、可预测的热门视频）用推送，首次访问也能命中。内容海量、长尾、各地热点不同的（如推特、电商图片）用拉取，维护成本低，只缓存真正被请求的内容。
> Push for small, slow-changing content that everyone wants (big release downloads, predictable hit videos), so even the first request hits. Pull for huge, long-tail content with regional hot spots (Twitter, e-commerce images): low upkeep, and only requested content is cached.

**Q3.** 发布了新版 `app.js`，用户却还拿到旧版，怎么解决？ You deployed a new `app.js` but users still get the old one. How do you fix it?

> [!success]- 答案 Answer
> 根本做法是用带内容哈希的文件名（`app.3f9a1c.js`），新版本就是新 URL，不会命中旧缓存；HTML 用短 TTL 或 `no-cache`，保证引用最新文件名。紧急情况下可以调用 CDN 的清除 API。
> The real fix is a content-hashed filename (`app.3f9a1c.js`), so a new version is a new URL that can't hit the old cache; give the HTML a short TTL or `no-cache` so it references the newest name. In an emergency, call the CDN's purge API.

**Q4.** 用户的个人主页能放 CDN 缓存吗？ Can a user's personal dashboard be cached on a CDN?

> [!success]- 答案 Answer
> 不能按普通方式缓存，否则一个用户可能看到另一个用户的数据。用 `Cache-Control: private`（只允许浏览器缓存）或 `no-store`。页面里公共的静态资源（CSS、JS、图片）仍然可以走 CDN。
> Not as a normal cached page, or one user could see another's data. Use `Cache-Control: private` (browser only) or `no-store`. The page's shared static assets (CSS, JS, images) can still go through the CDN.

**Q5.** 一个 PoP 宕机会怎样？ What happens when a PoP goes down?

> [!success]- 答案 Answer
> CDN 的 GeoDNS 或 Anycast 路由会把用户转到下一个最近的健康 PoP。延迟会稍高，但内容仍然可用，这就是 CDN 提供的冗余。
> The CDN's GeoDNS or Anycast routing sends users to the next closest healthy PoP. Latency rises a bit, but the content stays available: that's the redundancy a CDN provides.

**Q6.** 拉取式 CDN 的缺点是什么？怎么缓解？ What are the downsides of a pull CDN, and how do you soften them?

> [!success]- 答案 Answer
> 每个 PoP 第一次请求都要回源（冷启动），TTL 短时还会频繁回源，内容突然爆火时源站可能被大量未命中打垮。缓解方法：合理的长 TTL、源站护盾（分层缓存）合并回源请求、对可预测的热门内容提前预热。
> Each PoP's first request goes to the origin (a cold start), short TTLs cause frequent origin fetches, and a sudden viral item can flood the origin with misses. Soften it with sensible long TTLs, an origin shield (tiered caching) that collapses origin fetches, and pre-warming predictable hits.

## 10. 🔗 相关 Related

- ⬅️ 上一篇 Previous: [[API Design|API 设计 API Design]]
- [[Computer Architecture|计算机架构 Computer Architecture]]
- [[Application Architecture|应用架构 Application Architecture]]
- [[Design Requirements|设计需求 Design Requirements]]
- [[DNS and URLs|域名系统与 URL 基础 DNS and URLs]]
- [[HTTP|超文本传输协议 HTTP]]
- [[📌 系统设计总览|系统设计总览 System Design Overview]]
- ➡️ 下一篇 Next: [[Proxies and Load Balancers|代理与负载均衡器 Proxies and Load Balancers]]
