---
title: "缓存 Caching"
aliases:
  - 缓存
  - Caching
  - 缓存命中率 Cache Hit Ratio
  - 写入策略 Cache Write Policies
  - 旁路缓存 Cache-Aside
  - 缓存淘汰策略 Cache Eviction Policies
  - 缓存击穿 Cache Stampede
tags:
  - System-Design
  - Caching
  - Interview-Prep
created: 2026-12-27
sort-date: 2026-12-24
---
# 🗄️ 缓存 Caching

> [!abstract] 一句话总结 One-line summary
> 缓存就是把数据的**副本**放到更快、更近的地方，用**有限的空间**和**可能过期的数据**换取更低的延迟和更少的后端负载。
> Caching keeps a **copy** of data somewhere faster or closer, trading **limited space** and **possible staleness** for lower latency and less load on the backend.

## 1. 太长不看 TL;DR

- **🎯 命中率 Hit ratio:** 命中次数除以总请求数，越高越好；它决定缓存值不值得。
  Hits divided by total requests; higher is better, and it decides whether a cache is worth having.
- **🌐 浏览器查找顺序 Browser lookup order:** 内存缓存 → 磁盘缓存 → 网络请求。
  Memory cache → disk cache → network request.
- **✍️ 三种写入策略 Three write policies:** 绕写只写存储；直写同时写缓存和存储；回写先写缓存、稍后写存储。
  Write-around writes only to storage; write-through writes to both; write-back writes to the cache now and storage later.
- **🧹 三种淘汰策略 Three eviction policies:** 先进先出（FIFO）、最近最少使用（LRU，常见默认选择）、最不经常使用（LFU）。
  FIFO (first in, first out), LRU (least recently used, the common default) and LFU (least frequently used).
- **⚠️ 最难的部分 The hard part:** 多份副本会不一致，所以要想清楚过期时间和失效方式。
  Multiple copies drift apart, so plan expiry and invalidation.

## 2. 🎯 核心概念 Overview

同一个思路出现在每一层，越靠近使用者，通常越快也越小：
The same idea appears at every layer; closer to the consumer usually means faster and smaller:

| 层 Layer | 例子 Example | 省掉了什么 What it saves |
| --- | --- | --- |
| 处理器 CPU | 一级到三级缓存 L1/L2/L3 | 访问内存 A trip to RAM |
| 浏览器 Browser | 内存缓存和磁盘缓存 Memory and disk cache | 网络请求 A network request |
| 边缘 Edge | [[CDN\|内容分发网络 CDN]] | 跨洋往返和源站负载 Long round trips and origin load |
| 应用服务器 App server | 进程内的映射 An in-process map | 访问共享缓存或数据库 A call to the shared cache or database |
| 共享缓存 Shared cache | Redis, Memcached | 数据库查询 A database query |

| 术语 Term | 含义 Meaning |
| --- | --- |
| 命中 Cache hit | 在缓存里找到了可用的数据 Usable data was found in the cache |
| 未命中 Cache miss | 没找到，或找到了但已经过期 Not found, or found but expired |
| 过期数据 Stale data | 副本和真实数据源不一致 The copy no longer matches the source of truth |
| 生存时间 TTL | 副本多久后自动过期 How long until a copy expires |
| 淘汰 Eviction | 空间满了，移除一些条目 Removing entries because space ran out |
| 失效 Invalidation | 数据变了，删除或更新副本 Removing or updating a copy because the data changed |

**命中率公式 Hit ratio formula:**

$$
\text{hit ratio} = \frac{\text{hits}}{\text{hits} + \text{misses}}
$$

> [!important] 为什么最后几个百分点很重要 Why the last few percent matter
> 命中率从 90% 升到 99%，看起来只多了 9 个百分点，但未命中从 10% 降到 1%，数据库收到的读请求只剩原来的**十分之一**。
> Going from 90% to 99% looks like a small gain, but misses fall from 10% to 1%, so the database sees only **a tenth** of the reads it did before.

## 3. 🌐 客户端缓存 Client-Side Caching

浏览器加载资源时按顺序查找：
A browser looks for a resource in this order:

1. **⚡ 内存缓存 Memory cache:** 最快，通常只保留到标签页关闭。
   Fastest, usually kept only until the tab closes.
2. **💾 磁盘缓存 Disk cache:** 重启后还在，比内存慢，但通常比网络快得多。
   Survives restarts; slower than memory but usually much faster than the network.
3. **🌍 网络请求 Network request:** 前两步都未命中，才去找服务器或 CDN。
   Only when both miss does it go to the server or CDN.

> [!example] 课程里的例子 Example from the lesson
> `neetcode.io` 的 `main.cf2a0447c0ac9f9e.js` 是静态文件：走网络约 123 ms，走磁盘缓存约 11 ms。文件名里有内容哈希，内容一变 URL 就变，所以可以放心长期缓存。
> `main.cf2a0447c0ac9f9e.js` on `neetcode.io` is a static file: about 123 ms over the network and 11 ms from the disk cache. The name contains a content hash, so new content means a new URL and the file is safe to cache for a long time.

副本过期后不一定要重新下载：浏览器可以带上 `If-None-Match`（ETag）去验证，没变时服务器只返回 `304 Not Modified`，不带正文。缓存规则由 `Cache-Control` 头控制，见 [[CDN|内容分发网络 CDN]] 第 5 节。
An expired copy doesn't always need a full download: the browser can revalidate with `If-None-Match` (an ETag), and if nothing changed the server returns `304 Not Modified` with no body. The `Cache-Control` header sets the rules; see section 5 of [[CDN|CDN]].

## 4. 📖 服务器端读取 Server-Side Reads

服务器不可能缓存所有数据，所以只缓存**热点**：少数推文获得绝大部分浏览量。最常见的读取方式是**旁路缓存**：
A server can't cache everything, so it caches what is **hot**: a few tweets get most of the views. The most common read pattern is **cache-aside**:

1. 先查缓存，命中就直接返回。
   Check the cache; on a hit, return it.
2. 未命中就查数据库。
   On a miss, query the database.
3. 把结果写入缓存并设置 TTL，再返回。
   Store the result in the cache with a TTL, then return it.

> [!note] 旁路与读穿透 Cache-aside vs read-through
> 两者流程相同，区别在于谁去查数据库：旁路缓存由**应用代码**负责，读穿透由**缓存层自己**负责（拉取式 CDN 就是这样）。
> The flow is the same; the difference is who queries the database. In cache-aside it's the **application code**; in read-through it's the **cache layer itself** (as in a pull CDN).

## 5. ✍️ 写入策略 Write Policies

| 策略 Policy | 写到哪里 Where writes go | 优点 Pros | 缺点 Cons | 适合 Best for |
| --- | --- | --- | --- | --- |
| 绕写 Write-around | 只写存储，读到时才进缓存 Storage only; cached when read | 缓存不会被没人看的数据占满 The cache isn't filled with data nobody reads | 首次读取必然未命中；更新时要让旧副本失效 The first read misses; updates must invalidate the old copy | 写多，但大部分很少被读（普通推文） Many writes that are rarely read (ordinary tweets) |
| 直写 Write-through | 同步写缓存和存储 Cache and storage, synchronously | 缓存保持最新，写完就能命中 The cache stays fresh and new data hits right away | 写入更慢；会缓存没人看的数据 Slower writes; caches data nobody reads | 写完马上会读，希望尽量少出现旧数据 Read soon after writing, with little tolerance for staleness |
| 回写 Write-back | 先写缓存，稍后异步写存储 Cache first, storage later | 写入最快，还能合并多次写入 Fastest writes, and repeated writes are merged | 落盘前缓存宕机会**丢数据** **Data loss** if the cache dies before flushing | 写入频繁、能容忍少量丢失（浏览量、点赞数） Frequent writes that tolerate small losses (view and like counts) |

> [!tip] 面试默认答案 Default interview answer
> 读多写少的系统：旁路缓存加 TTL，写入时先更新数据库，再**删除**缓存键。删除比更新安全，因为两个并发写入可能以错误的顺序更新缓存，留下旧值。
> For a read-heavy system, use cache-aside with a TTL; on writes, update the database, then **delete** the cache key. Deleting is safer than updating, because two concurrent writes could update the cache in the wrong order and leave the old value there.

## 6. 🧹 淘汰策略 Eviction Policies

| 策略 Policy | 淘汰谁 What it evicts | 优点 Pros | 缺点 Cons | 实现 Implementation |
| --- | --- | --- | --- | --- |
| 先进先出 FIFO | 最早进入的 The oldest entry | 最简单 Simplest | 不管热不热，热点也会被淘汰 Ignores usage, so hot items get evicted | 队列加哈希表 Queue + hash map |
| 最近最少使用 LRU | 最久没被访问的 The entry unused for longest | 符合时间局部性，适应热点变化 Fits temporal locality and adapts to new trends | 一次大范围扫描会冲掉热点 One large scan can flush hot items | 哈希表加双向链表，O(1) 操作 Hash map + doubly linked list, O(1) operations |
| 最不经常使用 LFU | 访问次数最少的 The entry with the fewest accesses | 长期热点留得住 Keeps long-term favorites | 旧热点赖着不走，新数据难留下 Old favorites linger and new items struggle to stay | 哈希表加按次数分组的链表 Hash map + lists grouped by count |

> [!example] 推特为什么更适合最近最少使用 Why LRU suits Twitter
> 一条 2013 年的爆款推文累计次数极高，在纯 LFU 里几乎不会被淘汰，即使现在没人看。LRU 只看最近是否被访问，更符合“新内容更热”的规律。
> A viral tweet from 2013 has a huge count, so plain LFU almost never evicts it even if nobody reads it now. LRU only looks at recent access, which better fits a feed where new content is hot.

Java 里最短的 LRU 写法是 `LinkedHashMap` 的访问顺序模式：
The shortest LRU in Java is `LinkedHashMap` in access-order mode:

```java
import java.util.LinkedHashMap;
import java.util.Map;

class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LruCache(int capacity) {
        super(16, 0.75f, true);          // true = 按访问顺序 access order
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;        // 超出容量就淘汰最久未用的 evict the least recently used
    }
}
```

它不是线程安全的；生产环境通常用 Caffeine 这样的库。面试常要求手写，结构见 [[链表 Linked List|链表 Linked List]]。
It isn't thread-safe; production code usually uses a library such as Caffeine. Interviews often ask you to build it by hand; see [[链表 Linked List|Linked List]] for the structure.

## 7. 🚨 常见问题 Common Problems

课程没有讲这些，但面试官经常追问：
The lesson doesn't cover these, but interviewers often ask about them:

| 问题 Problem | 发生了什么 What happens | 对策 Fix |
| --- | --- | --- |
| 击穿 Cache stampede | 一个热点键过期，大量请求同时打到数据库 A hot key expires and many requests hit the database at once | 加锁只让一个请求重建；提前刷新 Let one request rebuild it under a lock; refresh early |
| 穿透 Cache penetration | 反复查询不存在的键，每次都未命中 Repeated lookups of keys that don't exist always miss | 短时间缓存空结果；布隆过滤器 Cache the empty result (short TTL); a Bloom filter |
| 雪崩 Cache avalanche | 大量键同时过期，或缓存整体宕机 Many keys expire together, or the whole cache goes down | 给 TTL 加随机抖动；缓存做副本；限流 Add random jitter to TTLs; replicate the cache; rate limit |
| 热点键 Hot key | 一个键的流量压垮单个缓存节点 One key's traffic overloads a single cache node | 加进程内缓存；把键复制到多个节点 Add an in-process cache; copy the key to several nodes |

> [!warning] 什么时候不该缓存 When not to cache
> 数据频繁变化又必须准确（如扣款时的余额）、很少被重复读取，或者数据源本来就够快。缓存会增加复杂度和不一致的风险。
> Skip it when data changes often and must be exact (a balance during a debit), is rarely read twice, or the source is already fast enough. A cache adds complexity and a risk of inconsistency.

## 8. ⚠️ 对课程原文的澄清 Clarifications to the Lesson Text

- **谁管理处理器缓存 Who manages the CPU cache:** 原文说由操作系统决定放什么。实际上 L1/L2/L3 由**硬件**管理；操作系统管理的是磁盘文件的页缓存。
  The lesson says the operating system decides. In fact L1/L2/L3 are managed by **hardware**; the OS manages the page cache for disk files.
- **缓存的容量 Cache size:** “只有 KB 或 MB”说的是处理器缓存。Redis 这样的缓存通常有几 GB 到几百 GB，浏览器磁盘缓存也能到几百 MB 以上。
  "Just kilobytes or megabytes" describes CPU caches. A cache like Redis often holds gigabytes to hundreds of gigabytes, and a browser's disk cache can reach hundreds of megabytes or more.
- **回写何时落盘 When write-back flushes:** 原文说缓存满了才写磁盘。更准确地说，脏数据在**被淘汰时**写回，很多系统也会定时或批量写回。原文也没提最大的风险：落盘前宕机会丢数据。
  The lesson says only when the cache is full. More precisely, dirty entries are written back **when evicted**, and many systems also flush periodically or in batches. It also omits the main risk: a crash before the flush loses data.
- **直写的一致性 Write-through consistency:** 直写能大幅减少旧数据，但不是绝对保证：如果由应用分别写两处，其中一次可能失败；绕过缓存直接改数据库也会造成不一致。主要代价是写入延迟和缓存空间，而不是“内存总线”。
  Write-through greatly reduces staleness but isn't an absolute guarantee: if the app writes to both places, one write can fail, and changes made directly in the database bypass the cache. The main costs are write latency and cache space, not the "memory bus".
- **一百个资源的延迟 The 100-resource example:** 浏览器会并行加载资源，所以总时间不是简单相加。结论仍然成立：缓存让页面明显更快，也节省带宽和服务器负载。
  Browsers load resources in parallel, so delays don't simply add up. The conclusion still holds: caching makes pages noticeably faster and saves bandwidth and server load.
- **旧热点永不淘汰 LFU and old favorites:** 这是纯 LFU 的问题。实际实现会让计数随时间衰减，例如 Redis 的 LFU 模式。
  This is a problem with plain LFU. Real implementations decay the counts over time, as Redis's LFU mode does.

## 9. 🧩 复习题 Review Questions

**Q1.** 三种写入策略有什么区别？ How do the three write policies differ?

> [!success]- 答案 Answer
> 绕写只写存储，读到时才进缓存，省空间但首次读取未命中。直写同步写两处，缓存保持最新但写入更慢。回写先写缓存、稍后写存储，写入最快，但宕机可能丢数据。
> Write-around writes only to storage and caches on read: it saves space, but the first read misses. Write-through writes to both synchronously: a fresh cache but slower writes. Write-back writes to the cache first and storage later: the fastest writes, but a crash can lose data.

**Q2.** 视频浏览量计数器用哪种写入策略？ Which write policy fits a video view counter?

> [!success]- 答案 Answer
> 回写。写入极其频繁，可以在缓存里累加，每隔几秒批量写入数据库；丢失少量计数可以接受。如果计数关系到付款，就要用持久化的日志或队列。
> Write-back. Writes are very frequent, so increment in the cache and flush to the database in batches every few seconds; losing a few counts is acceptable. If the counts drive payments, use a durable log or queue instead.

**Q3.** 什么时候 LRU 比 LFU 好？反过来呢？ When is LRU better than LFU, and vice versa?

> [!success]- 答案 Answer
> 热点随时间变化时用 LRU（信息流、新闻）。热门集合长期稳定时用 LFU（经典商品、常用配置），它也更能抵抗一次性扫描。
> Use LRU when what's hot changes over time (feeds, news). Use LFU when the popular set is stable (classic products, common settings); it also resists one-off scans better.

**Q4.** 怎么用 O(1) 实现 LRU？ How do you implement LRU in O(1)?

> [!success]- 答案 Answer
> 哈希表把键映射到节点，双向链表按使用顺序排列。访问时把节点移到最前；满了就删除最后一个节点，并从哈希表移除它的键。
> A hash map points from key to node, and a doubly linked list keeps usage order. On access, move the node to the front; when full, remove the last node and delete its key from the map.

**Q5.** 更新数据库后，怎么处理缓存里的旧值？ After updating the database, what do you do with the old cached value?

> [!success]- 答案 Answer
> 通常删除缓存键，让下一次读取重新加载，并用 TTL 兜底，以防删除失败或并发读取写回旧值。这是最终一致；必须读到最新值的操作应该直接读主数据库。
> Usually delete the key so the next read reloads it, with a TTL as a safety net in case the delete fails or a concurrent read puts the old value back. This is eventually consistent; operations that need the latest value should read the primary database.

**Q6.** 一个热点键过期后数据库被打垮，怎么办？ A hot key expires and the database is overwhelmed. What do you do?

> [!success]- 答案 Answer
> 这是缓存击穿。用锁或请求合并，只让一个请求查数据库，其他请求等待或先返回旧值；也可以在过期前后台刷新热点键。
> That's a cache stampede. Use a lock or request coalescing so only one request queries the database while the others wait or get the stale value; you can also refresh hot keys in the background before they expire.

## 10. 🔗 相关 Related

- ⬅️ 上一篇 Previous: [[API Design|API 设计 API Design]]
- [[Computer Architecture|计算机架构 Computer Architecture]]
- [[Design Requirements|设计需求 Design Requirements]]
- [[HTTP|超文本传输协议 HTTP]]
- [[链表 Linked List|链表 Linked List]]
- [[📌 系统设计总览|系统设计总览 System Design Overview]]
- ➡️ 下一篇 Next: [[CDN|内容分发网络 CDN]]
