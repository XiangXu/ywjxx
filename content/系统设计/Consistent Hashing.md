---
title: "一致性哈希 Consistent Hashing"
aliases:
  - 一致性哈希
  - Consistent Hashing
  - 哈希环 Hash Ring
  - 虚拟节点 Virtual Nodes
tags:
  - System-Design
  - Load-Balancing
  - Interview-Prep
created: 2026-12-27
---
# 💍 一致性哈希 Consistent Hashing

> [!abstract] 一句话总结 One-line summary
> 把服务器和键都哈希到同一个**环**上，每个键归顺时针方向遇到的第一台服务器。增减一台服务器时，只有**一小部分键**需要搬家。
> Hash both servers and keys onto the same **ring**; each key belongs to the first server clockwise from it. Adding or removing one server moves only **a small share of the keys**.

## 1. 太长不看 TL;DR

- **🎯 为什么用哈希 Why hash:** 同一个键总是落到同一台服务器，它的本地缓存或数据才用得上。
  The same key keeps reaching the same server, so that server's local cache or data stays useful.
- **💥 取模的问题 The problem with modulo:** 用 `hash(key) % N` 时，服务器数量一变，大部分键都会换服务器。
  With `hash(key) % N`, most keys change servers whenever the server count changes.
- **💍 一致性哈希 Consistent hashing:** 从 N 台中移除一台，平均只有约 1/N 的键移动；加到 N+1 台时约 1/(N+1)。
  Removing one of N servers moves about 1/N of the keys on average; growing to N+1 moves about 1/(N+1).
- **👥 虚拟节点 Virtual nodes:** 每台服务器在环上放很多个点，让负载更均匀，故障时也由多台服务器分担。
  Each server gets many points on the ring, which evens out load and spreads a failed server's keys over many others.
- **🧭 什么时候用 When to use it:** 服务器持有**和键绑定的状态**（缓存、分片）时用；服务器无状态时，轮询或最少连接更简单。
  Use it when servers hold **state tied to a key** (caches, shards). For stateless servers, round robin or least connections is simpler.

## 2. 💥 普通哈希的问题 The Problem with Regular Hashing

对请求里的标识（用户 ID、IP、缓存键）取哈希，再对服务器数量取模，就得到服务器编号。为了方便计算，下面假设哈希值就是数字本身。
Hash an identifier from the request (user ID, IP, cache key), then take it modulo the number of servers to get a server number. To keep the math easy, assume below that each key hashes to itself.

服务器 2 宕机，数量从 3 变成 2：
Server 2 goes down, so the count drops from 3 to 2:

| 键 Key | 之前 Before (`% 3`) | 之后 After (`% 2`) | 结果 Result |
| --- | --- | --- | --- |
| 9 | 0 | 1 | 不必要的移动 Moved needlessly |
| 10 | 1 | 0 | 不必要的移动 Moved needlessly |
| 11 | 2 | 1 | 必须移动 Had to move |

服务器 0 和 1 都还活着，键 9 和 10 却也换了位置，它们的缓存全部未命中。如果后面是数据库，大量未命中会同时压过去，见[[Caching|缓存 Caching]]。
Servers 0 and 1 are still healthy, yet keys 9 and 10 moved too, so both miss their caches. If a database sits behind the cache, those misses all hit it at once; see [[Caching|Caching]].

> [!important] 关键数字 Key numbers
> 哈希均匀时，取模方式从 3 台变 2 台约有 2/3 的键移动，从 10 台变 11 台约有 10/11（91%）移动。理想情况只需移动 1/3 和 1/11。
> With a uniform hash, modulo moves about 2/3 of the keys going from 3 servers to 2, and about 10/11 (91%) going from 10 to 11. The ideal is only 1/3 and 1/11.

## 3. 💍 哈希环 The Hash Ring

1. 把哈希函数的整个取值范围看成一个首尾相接的环。
   Treat the hash function's whole output range as a ring whose end joins its start.
2. 对服务器的名字取哈希，把服务器（节点）放到环上。
   Hash each server's name to place it (a node) on the ring.
3. 对键取哈希，然后**顺时针**走，遇到的第一个节点就负责这个键；走过终点就绕回起点。
   Hash the key, then walk **clockwise**: the first node at or after that point owns the key, wrapping past the end to the start.

```mermaid
flowchart LR
    N0["🖥️ Node 0 @ 90°"] -->|"91° to 210°"| N1["🖥️ Node 1 @ 210°"]
    N1 -->|"211° to 330°"| N2["🖥️ Node 2 @ 330°"]
    N2 -->|"331° to 90° (wraps)"| N0
```

箭头上的范围归箭头指向的节点。用 360 度的环演示：
Each range on an arrow belongs to the node the arrow points to. On a 360-degree ring:

| 键的位置 Key position | 正常 Normal | 节点 2 宕机 Node 2 down | 在 270° 加节点 3 Add Node 3 at 270° |
| --- | --- | --- | --- |
| 40° | 节点 0 Node 0 | 节点 0 Node 0 | 节点 0 Node 0 |
| 150° | 节点 1 Node 1 | 节点 1 Node 1 | 节点 1 Node 1 |
| 250° | 节点 2 Node 2 | **节点 0 Node 0** | **节点 3 Node 3** |
| 350° | 节点 0，绕回 Node 0, wraps | 节点 0 Node 0 | 节点 0 Node 0 |

- **➖ 移除节点 Removing a node:** 只有它自己的键移动，交给顺时针的下一个节点。
  Only its own keys move, to the next node clockwise.
- **➕ 添加节点 Adding a node:** 只从顺时针的下一个节点接走一段键，其他节点不受影响。
  It takes over a slice of keys from the next node clockwise; the other nodes are untouched.

## 4. 👥 虚拟节点 Virtual Nodes

每台服务器只有一个点时有两个问题：
With only one point per server, there are two problems:

- **⚖️ 负载不均 Uneven load:** 随机位置的间隔有大有小，有的服务器分到的范围大很多。
  Random positions leave gaps of very different sizes, so some servers own far more of the ring.
- **🌊 故障集中 Concentrated failure:** 宕机节点的键**全部**压到下一个节点。上面的例子里，节点 0 的范围从 120° 变成 240°，负载翻倍，可能引发连锁故障。
  **All** of a dead node's keys land on the next one. In the example above, Node 0's range grows from 120° to 240°, doubling its load and risking a cascading failure.

解决办法：每台服务器用不同的后缀哈希多次（`server-1#0`、`server-1#1` 等），在环上放很多个点。
The fix: hash each server many times with different suffixes (`server-1#0`, `server-1#1` and so on) to place many points on the ring.

下面用第 5 节的代码实测，把 10 万个键分给 10 台服务器（理想值是每台 10,000 个）：
Measured with the code in section 5, spreading 100,000 keys over 10 servers (the ideal is 10,000 each):

| 每台的虚拟节点 Virtual nodes per server | 最少的服务器 Least loaded | 最多的服务器 Most loaded |
| --- | --- | --- |
| 1 | 1,264 | 30,430 |
| 10 | 4,343 | 16,877 |
| 100 | 7,871 | 12,389 |
| 1,000 | 9,436 | 10,665 |

> [!tip] 还有一个好处 One more benefit
> 机器配置不同时，给更强的服务器更多虚拟节点，就相当于加权。代价是占用更多内存，成员变化时要更新的点也更多。
> When machines differ in size, give stronger servers more virtual nodes, which acts as a weight. The cost is more memory and more points to update when membership changes.

## 5. 💻 代码 Java Implementation

用 `TreeMap` 表示环：`ceilingEntry` 找到大于等于该哈希的第一个节点，找不到就绕回 `firstEntry`。
A `TreeMap` models the ring: `ceilingEntry` finds the first node at or after the hash, and `firstEntry` handles the wrap-around.

```java
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.Map;
import java.util.TreeMap;

class ConsistentHashRing {
    private final TreeMap<Long, String> ring = new TreeMap<>();
    private final int virtualNodes;

    ConsistentHashRing(int virtualNodes) {
        this.virtualNodes = virtualNodes;
    }

    void addServer(String server) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.put(hash(server + "#" + i), server);
        }
    }

    void removeServer(String server) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.remove(hash(server + "#" + i));
        }
    }

    String getServer(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("No servers");
        Map.Entry<Long, String> entry = ring.ceilingEntry(hash(key));
        return (entry != null ? entry : ring.firstEntry()).getValue();
    }

    private static long hash(String s) {
        try {
            byte[] digest = MessageDigest.getInstance("MD5")
                    .digest(s.getBytes(StandardCharsets.UTF_8));
            return ByteBuffer.wrap(digest).getLong();
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

设 N 是服务器数量，V 是每台服务器的虚拟节点数：
With N servers and V virtual nodes per server:

| 操作 Operation | 复杂度 Complexity |
| --- | --- |
| 查找服务器 Look up a server | `O(log(N × V))` |
| 添加或移除服务器 Add or remove a server | `O(V × log(N × V))` |
| 环占用的空间 Space for the ring | `O(N × V)` |

> [!warning] 常见陷阱 Common pitfalls
> - 所有客户端或负载均衡器必须用**相同的**哈希函数和成员列表，否则同一个键会被送到不同的服务器。
>   Every client or load balancer must use the **same** hash function and member list, or one key gets routed to different servers.
> - 不要用 `String.hashCode()` 放置节点：相似的名字会得到相近的值，在环上挤成一团。用 MD5、MurmurHash 或 xxHash 这类分布均匀的哈希，这里不需要加密强度。
>   Don't place nodes with `String.hashCode()`: similar names get nearby values and bunch up on the ring. Use a well-distributed hash such as MD5, MurmurHash or xxHash; cryptographic strength isn't needed here.
> - 上面的代码不是线程安全的，也忽略了极少见的哈希冲突（后放的点会覆盖先放的点）。
>   The code above isn't thread-safe, and it ignores very rare hash collisions (a later point overwrites an earlier one).

## 6. 🧭 什么时候用 When to Use It

| 场景 Scenario | 选择 Choice | 原因 Why |
| --- | --- | --- |
| 无状态的应用服务器 Stateless app servers | 轮询或最少连接 Round robin or least connections | 哪台处理都一样 Any server will do |
| 分布式缓存 Distributed cache | 一致性哈希 Consistent hashing | 扩缩容时保住大部分命中 Keeps most hits when scaling |
| CDN 节点内的缓存服务器 Cache servers inside a CDN location | 一致性哈希 Consistent hashing | 按 URL 选服务器，避免每台都存一份 Picks a server by URL, so not every server stores a copy |
| 分布式数据库分片 Database partitioning | 一致性哈希（Cassandra、DynamoDB 的思路） Consistent hashing (the idea behind Cassandra and DynamoDB) | 加节点时少搬数据 Moves less data when nodes join |

> [!note] 缓存和数据库的区别 Caches vs databases
> 缓存的键换了服务器，只是一次未命中，再加载就好。数据库不行：数据必须**真的迁移**过去，而且要提前有副本，节点宕机时才不会丢数据。常见做法是把每个键存到顺时针方向的前几台**不同的物理服务器**上。
> When a cache key changes servers, it's just a miss and a reload. A database can't do that: the data must **actually be migrated**, and replicas must already exist so a dead node doesn't lose data. A common approach stores each key on the first few **distinct physical servers** clockwise.

**它解决不了热点键 It doesn't fix hot keys:** 一个超级热门的键仍然只落到一台服务器。要靠多副本、本地缓存，或者限制每台的负载上限、超出就顺延（有界负载的一致性哈希）。
One extremely popular key still lands on one server. Handle it with replicas, a local cache, or a per-server load cap that spills over to the next node (consistent hashing with bounded loads).

## 7. ⚠️ 对课程原文的澄清 Clarifications to the Lesson Text

- **环的大小 Ring size:** 原文说 M（环上的位置数）常常等于服务器数量，这是错的。M 是**固定的**，而且远大于服务器数量，比如 2³² 或 2⁶⁴。如果 M 跟着服务器数量变，就退回到了取模的老问题。
  The lesson says M (the number of ring positions) is often equal to the number of servers, which is wrong. M is **fixed** and far larger than the server count, such as 2³² or 2⁶⁴. If M followed the server count, we'd be back to the modulo problem.
- **取模的作用 What the modulus does:** 原文说取模能防止溢出，并且对均匀分布很关键。取模只是把哈希值映射到环的范围内；均匀靠的是**好的哈希函数**和虚拟节点。环覆盖整个哈希范围时甚至不用取模，上面的代码就是这样。
  The lesson says the modulus prevents overflow and is crucial for uniform distribution. It only maps the hash into the ring's range; uniformity comes from a **good hash function** and virtual nodes. If the ring spans the full hash range you don't need a modulus at all, as in the code above.
- **均匀分布 Uniform load:** 原文说一致性哈希能均匀分配负载，却没提虚拟节点。基本的环其实可能很不均匀，见第 4 节的实测。
  The lesson says consistent hashing distributes load uniformly but never mentions virtual nodes. A basic ring can be very uneven; see the measurements in section 4.
- **用 IP 当键 IP as the key:** 同一个 IP 不等于同一个用户：公司或运营商的 NAT 会让很多人共用一个 IP，手机换网络时 IP 也会变。有用户 ID 或缓存键时优先用它们。请求 ID 每次都不同，不适合用来保持粘性。
  One IP isn't one user: corporate or carrier NAT puts many people behind a single IP, and a phone's IP changes when it switches networks. Prefer a user ID or cache key when you have one. A request ID is different every time, so it can't provide stickiness.
- **CDN 的用法 How CDNs use it:** 把用户送到附近的区域靠的是 GeoDNS 或 Anycast，不是一致性哈希。一致性哈希通常用在一个节点**内部**，按 URL 选缓存服务器，见[[CDN|内容分发网络 CDN]]。
  GeoDNS or Anycast sends users to a nearby region, not consistent hashing. Consistent hashing is typically used **inside** a location to pick a cache server by URL; see [[CDN|CDN]].

## 8. 🧩 复习题 Review Questions

**Q1.** 为什么不直接用 `hash(key) % N`？ Why not just use `hash(key) % N`?

> [!success]- 答案 Answer
> 服务器数量一变，大部分键都会映射到别的服务器，缓存大面积失效，后端可能被瞬间压垮。一致性哈希平均只移动约 1/N 的键。
> When the server count changes, most keys map to a different server, so caches miss widely and the backend can be overwhelmed. Consistent hashing moves only about 1/N of the keys on average.

**Q2.** 环上的一个节点宕机，会发生什么？ What happens when a node on the ring goes down?

> [!success]- 答案 Answer
> 它的键交给顺时针的下一个节点，其他键不动。没有虚拟节点时，下一个节点要独自承受全部负载；有虚拟节点时，这些键会分散到多台服务器。
> Its keys go to the next node clockwise and all other keys stay put. Without virtual nodes, that one neighbor takes the full load; with them, the keys spread across many servers.

**Q3.** 虚拟节点解决了什么问题？代价是什么？ What do virtual nodes solve, and what do they cost?

> [!success]- 答案 Answer
> 让负载更均匀，分散故障节点的负载，还能按机器配置加权。代价是更多内存、稍慢的查找，以及成员变化时更多的更新。
> They even out load, spread a failed node's load, and allow weighting by machine size. The cost is more memory, slightly slower lookups and more updates when membership changes.

**Q4.** 怎么用 Java 实现哈希环？查找的复杂度是多少？ How would you implement a hash ring in Java, and what does a lookup cost?

> [!success]- 答案 Answer
> 用 `TreeMap<Long, String>` 保存节点的哈希和服务器名。查找时调用 `ceilingEntry(hash)`，返回 `null` 就用 `firstEntry()` 绕回。复杂度是 `O(log(N × V))`。也可以用有序数组加二分查找。
> Store node hashes and server names in a `TreeMap<Long, String>`. Look up with `ceilingEntry(hash)` and wrap around with `firstEntry()` if it returns `null`. A lookup is `O(log(N × V))`. A sorted array with binary search also works.

**Q5.** 什么时候不需要一致性哈希？ When don't you need consistent hashing?

> [!success]- 答案 Answer
> 服务器无状态，或者状态都在 Redis 这样的共享存储里时。任何服务器都能处理任何请求，轮询或最少连接更简单，负载通常也更均匀。
> When servers are stateless, or their state lives in shared storage such as Redis. Any server can handle any request, so round robin or least connections is simpler and usually balances load better.

**Q6.** Redis Cluster 用的是一致性哈希吗？ Does Redis Cluster use consistent hashing?

> [!success]- 答案 Answer
> 不是。它用固定的 16384 个**哈希槽**：`CRC16(key) mod 16384` 决定槽，再由一张表记录每个槽归哪个节点。槽的数量不变，加节点时只迁移一部分槽，所以同样避免了大规模移动。
> No. It uses a fixed set of 16,384 **hash slots**: `CRC16(key) mod 16384` picks the slot, and a table records which node owns each slot. The slot count never changes and adding a node migrates only some slots, so it also avoids mass movement.

## 9. 🔗 相关 Related

- ⬅️ 上一篇 Previous: [[Proxies and Load Balancers|代理与负载均衡器 Proxies and Load Balancers]]
- ➡️ 下一篇 Next: [[SQL Databases|关系型数据库 SQL Databases]]
- [[Caching|缓存 Caching]]
- [[CDN|内容分发网络 CDN]]
- [[Application Architecture|应用架构 Application Architecture]]
- [[📌 系统设计总览|系统设计总览 System Design Overview]]
