---
title: "代理与负载均衡器 Proxies and Load Balancers"
aliases:
  - 代理与负载均衡器
  - Proxies and Load Balancers
  - 正向代理 Forward Proxy
  - 反向代理 Reverse Proxy
  - 负载均衡器 Load Balancer
  - 负载均衡策略 Load Balancing Strategies
  - 四层与七层负载均衡 L4 vs L7 Load Balancing
tags:
  - System-Design
  - Networking
  - Interview-Prep
created: 2026-12-25
---
# ⚖️ 代理与负载均衡器 Proxies and Load Balancers

> [!abstract] 一句话总结 One-line summary
> 代理是客户端和服务器之间的中间人：**正向代理**代表客户端、隐藏客户端；**反向代理**代表服务器、隐藏服务器。负载均衡器是最常见的反向代理，按某种策略把请求分给一组服务器。
> A proxy is a middleman between client and server: a **forward proxy** acts for the client and hides it; a **reverse proxy** acts for the servers and hides them. A load balancer is the most common reverse proxy, spreading requests across a group of servers by some strategy.

## 1. 太长不看 TL;DR

- 🙋 **正向代理 Forward proxy:** 客户端主动配置；服务器只看到代理的 IP。用于隐私、缓存、访问控制（公司或学校的网络过滤）。
  Configured by the client; the server only sees the proxy's IP. Used for privacy, caching and access control (company or school filtering).
- 🏢 **反向代理 Reverse proxy:** 客户端以为它就是服务器；用于负载均衡、TLS 终止、缓存、隐藏源站、限流。CDN 和负载均衡器都是反向代理。
  The client thinks it is the server; used for load balancing, TLS termination, caching, hiding the origin and rate limiting. CDNs and load balancers are both reverse proxies.
- 🔄 **常见策略 Common strategies:** 轮询、加权轮询、最少连接、按地理位置、哈希（见下一篇[[Consistent Hashing|一致性哈希 Consistent Hashing]]）。
  Round robin, weighted round robin, least connections, by location, and hashing (see the next note, [[Consistent Hashing|Consistent Hashing]]).
- 🧱 **四层与七层 L4 vs L7:** 四层只看 IP 和端口，快但不懂内容；七层看 HTTP 路径、头、Cookie，灵活但开销更大。
  L4 sees only IPs and ports: fast but content-blind. L7 reads HTTP paths, headers and cookies: flexible but more overhead.
- ❤️ **别忘了 Don't forget:** 健康检查（不发给挂掉的服务器），以及负载均衡器自身的单点故障问题。
  Health checks (stop sending to dead servers), and the load balancer itself being a single point of failure.

## 2. 🔀 正向代理与反向代理 Forward vs Reverse Proxy

### 2.1 🙋 正向代理 Forward proxy

就像请朋友帮你寄信：朋友换个信封、写上自己的回信地址，收信人只知道朋友的地址。
Like asking a friend to mail a letter for you: the friend puts it in a new envelope with their own return address, so the recipient only sees the friend's address.

```mermaid
flowchart LR
    C["💻 Client"] --> P["🙋 Forward proxy"] --> S["🖥️ Origin server"]
```

- 🕶️ **隐私 Privacy:** 服务器看到的是代理的 IP，不是客户端的。
  The server sees the proxy's IP, not the client's.
- 📦 **缓存 Caching:** 多个客户端请求相同内容时，代理可以直接返回缓存的副本。
  When many clients request the same content, the proxy can return a cached copy.
- 🚧 **访问控制 Access control:** 公司或学校用它屏蔽某些网站、记录访问日志。
  Companies and schools use it to block sites and log access.

### 2.2 🏢 反向代理 Reverse proxy

站在服务器前面接收所有入站请求，再转发给后面合适的服务器。客户端只知道代理，不知道是哪台服务器处理的。
It sits in front of the servers, receives all inbound requests and forwards each to a suitable server behind it. The client only knows the proxy, not which server handled the request.

```mermaid
flowchart LR
    C["💻 Client"] --> R["🏢 Reverse proxy"]
    R --> S1["🖥️ Server 1"]
    R --> S2["🖥️ Server 2"]
    R --> S3["🖥️ Server 3"]
```

- ⚖️ **负载均衡 Load balancing:** 把请求分散到多台服务器。
  Spreads requests across many servers.
- 🔐 **TLS 终止 TLS termination:** 在代理处解密 HTTPS，后端服务器不用各自处理证书。
  Decrypts HTTPS at the proxy, so backend servers don't each manage certificates.
- 🛡️ **保护源站 Shielding the origin:** 隐藏后端 IP，集中做限流、WAF，并吸收部分 DDoS 流量。
  Hides backend IPs, centralizes rate limiting and WAF rules, and absorbs some DDoS traffic.
- 📦 **缓存与压缩 Caching and compression:** 缓存常用响应、压缩响应体；CDN 就是全球分布的反向代理缓存。
  Caches common responses and compresses bodies; a CDN is a globally distributed reverse-proxy cache.

| 维度 Aspect | 正向代理 Forward proxy | 反向代理 Reverse proxy |
| --- | --- | --- |
| 代表谁 Acts for | 客户端 The client | 服务器 The servers |
| 隐藏谁 Hides | 客户端 The client | 服务器 The servers |
| 谁配置它 Who sets it up | 客户端或其网络管理员 The client or its network admin | 网站运营方 The site operator |
| 位置 Where it sits | 客户端一侧 Near the clients | 服务器一侧 Near the servers |
| 例子 Examples | 公司代理、Squid 等 Corporate proxies, Squid | Nginx, HAProxy, CDN, AWS ALB |

> [!tip] 记忆方法 How to remember
> 看“谁知道代理的存在”：正向代理是客户端知道、服务器不知道；反向代理是服务器知道、客户端不知道。
> Ask "who knows the proxy exists": with a forward proxy the client knows and the server doesn't; with a reverse proxy the servers know and the client doesn't.

## 3. ⚖️ 负载均衡器 Load Balancers

水平扩展后有多台服务器，负载均衡器决定**每个请求交给哪台**。目标：不让某台过载、提高利用率和响应速度、通过**健康检查**跳过挂掉的服务器。
After scaling horizontally there are many servers, and the load balancer decides **which one gets each request**. Goals: keep any one from overloading, improve utilization and response time, and skip dead servers through **health checks**.

### 3.1 🔄 负载均衡策略 Strategies

| 策略 Strategy | 怎么分配 How it picks | 适合 Best when | 缺点 Weakness |
| --- | --- | --- | --- |
| 轮询 Round robin | 按顺序轮流 Takes turns in order | 服务器相同、请求代价相近 Identical servers, similar request cost | 不看实时负载 Ignores live load |
| 加权轮询 Weighted round robin | 按权重比例轮流 Takes turns in proportion to weights | 服务器配置不同 Servers of different sizes | 权重是静态的 Weights are static |
| 最少连接 Least connections | 发给当前连接数最少的 Sends to the server with the fewest open connections | 请求耗时差别大、长连接 Very uneven request times, long-lived connections | 要跟踪连接状态 Must track connection state |
| 按地理位置 By location | 按用户 IP 路由到最近的区域 Routes by user IP to the nearest region | 全球用户，降低延迟 Global users, lower latency | IP 定位不精确 IP geolocation is approximate |
| 哈希 Hashing (IP / key) | 对 IP 或键取哈希选服务器 Hashes the IP or a key to pick a server | 需要同一用户落到同一台（缓存、会话） The same user must hit the same server (caches, sessions) | 增减服务器会重新分配，所以要一致性哈希 Adding or removing servers reshuffles keys, hence consistent hashing |

> [!example] 例子 Examples
> - **轮询 Round robin:** 三台服务器、五个请求 → A、B、C、A、B。
>   Three servers, five requests → A, B, C, A, B.
> - **加权轮询 Weighted:** A、B、C 权重 50%、25%、25%，四个请求 → A 处理 2 个，B 和 C 各 1 个。
>   A, B, C weighted 50%, 25%, 25%, four requests → A handles 2, B and C 1 each.
> - **最少连接 Least connections:** 黑五时有的用户只是浏览，有的在结账（慢）。结账请求堆在 A 上，A 的连接数就多，新请求会自动流向更闲的服务器。
>   On Black Friday some users only browse while others check out (slow). Checkout requests pile up on A, so A has more connections and new requests flow to less busy servers.

### 3.2 🧱 四层与七层 Layer 4 vs Layer 7

| 维度 Aspect | 四层 Layer 4（传输层 transport） | 七层 Layer 7（应用层 application） |
| --- | --- | --- |
| 看什么 Looks at | IP 地址、TCP/UDP 端口 IP addresses, TCP/UDP ports | HTTP 方法、路径、Host、头和 Cookie 等 HTTP method, path, Host, headers, cookies |
| 能否解密 TLS Decrypts TLS? | 通常不，直接转发加密字节流（有些也能终止 TLS，如 NLB 的 TLS 监听器） Usually not, it forwards the encrypted byte stream (some can terminate TLS, e.g. an NLB TLS listener) | 是，通常在这里终止 TLS Yes, usually terminates TLS here |
| 路由能力 Routing | 只能按连接分配 Per connection only | 按内容路由，如 `/api` 和 `/images` 分到不同服务组 Content-based, e.g. `/api` and `/images` go to different pools |
| 速度 Speed | 更快、开销小 Faster, less overhead | 更慢一些，要解析请求 A bit slower, must parse the request |
| 例子 Examples | AWS NLB, Google Maglev | AWS ALB, Nginx, HAProxy |

> [!important] 面试要点 Interview point
> 需要按路径或头路由、粘性会话、改写请求或在负载均衡器上做认证时，用七层；需要极高吞吐、非 HTTP 协议（数据库、游戏 UDP）或端到端加密时，用四层。大型系统常常两层都有：四层在前，七层在后。
> Pick L7 for routing by path or header, sticky sessions, request rewriting or auth at the load balancer. Pick L4 for very high throughput, non-HTTP protocols (databases, UDP games) or end-to-end encryption. Large systems often use both: L4 in front, L7 behind it.

### 3.3 ❤️ 健康检查与高可用 Health Checks and High Availability

- 🩺 **健康检查 Health checks:** 负载均衡器定期请求如 `/health` 的端点，连续失败就把服务器移出池子，恢复后再加回来。
  The load balancer regularly calls an endpoint such as `/health`, pulls a server from the pool after repeated failures, and adds it back once it recovers.
- 🧍 **单点故障 Single point of failure:** 只有一台负载均衡器时它挂了全站就挂。通常用主备一对（共享虚拟 IP）或多台加 DNS / Anycast；云负载均衡器本身就是分布式的。
  With a single load balancer, the whole site goes down when it does. Usually run an active-passive pair (sharing a virtual IP) or several behind DNS / Anycast; cloud load balancers are distributed already.
- 🍪 **粘性会话 Sticky sessions:** 七层可以用 Cookie（四层只能按源 IP）让同一用户总落到同一台服务器，但会让负载不均、服务器挂了会话就丢。更好的做法是让服务器**无状态**，会话放到 Redis 等共享存储。
  L7 can use a cookie (L4 only the source IP) to pin a user to one server, but it unbalances load and loses the session when that server dies. It's better to keep servers **stateless** and put sessions in shared storage such as Redis.

> [!tip] Java 类比 Java analogy
> 轮询就像 `servers.get(Math.floorMod(counter.getAndIncrement(), servers.size()))`（`counter` 是 `AtomicInteger`）；直接用 `%` 的话，计数溢出变负数后会抛 `IndexOutOfBoundsException`。最少连接就像每次取活跃连接数最小的服务器，类似一个按连接数排序的 `PriorityQueue`（计数变化时要重新排序）。
> Round robin is like `servers.get(Math.floorMod(counter.getAndIncrement(), servers.size()))` (with an `AtomicInteger` counter); a plain `%` throws `IndexOutOfBoundsException` once the counter overflows to negative. Least connections is like always taking the server with the fewest active connections, similar to a `PriorityQueue` ordered by connection count (re-ordered as counts change).

## 4. ⚠️ 对课程原文的澄清 Clarifications to the Lesson Text

- **最少连接的例子 The least connections example:** 原文说“A 处理结账、C 处理订阅”，这其实是按请求类型分工，不是最少连接。最少连接不看请求内容，只看每台服务器当前的连接数；慢请求占着连接，自然让那台服务器少接新请求。
  The lesson says "Server A handles checkout and Server C handles subscriptions", which is splitting by request type, not least connections. Least connections ignores request content and only counts each server's open connections; slow requests hold connections open, so that server naturally gets fewer new ones.
- **正向代理与 HTTPS Forward proxies and HTTPS:** 现在大部分流量是 HTTPS，正向代理通常只用 `CONNECT` 建一条加密隧道，看不到也缓存不了内容，只能按域名过滤。要检查内容就得做 TLS 拦截（企业设备上装自签根证书）。另外，代理自己能看到你访问了什么，隐私只是对目标服务器而言。
  Most traffic is HTTPS now, so a forward proxy usually just opens an encrypted tunnel with `CONNECT`; it can't see or cache the content and can only filter by domain. Inspecting content needs TLS interception (a company root certificate installed on devices). Also, the proxy itself sees what you visit; the privacy is only toward the destination server.
- **反向代理与 DDoS Reverse proxies and DDoS:** 原文说反向代理能防 DDoS。准确地说，它隐藏源站 IP、可以限流和过滤，大规模攻击要靠 CDN 或专门的清洗服务那样的大容量网络来吸收。单台 Nginx 本身扛不住大型 DDoS。
  The lesson says a reverse proxy protects against DDoS. More precisely, it hides the origin's IP and can rate limit and filter; absorbing large attacks takes a high-capacity network such as a CDN or a dedicated scrubbing service. A single Nginx box can't withstand a large DDoS on its own.
- **按地理位置 By location:** 通常不是一台负载均衡器看 IP 再转发（请求已经到了它那里），而是在更前面用 **GeoDNS** 或 **Anycast** 把用户送到最近的区域，也叫全局负载均衡（GSLB）。而且目标是**延迟最低**，不一定是地理上最近。
  Usually not one load balancer reading the IP and forwarding (the request has already reached it), but **GeoDNS** or **Anycast** further upstream sending users to the nearest region, also called global server load balancing (GSLB). And the goal is the **lowest latency**, which isn't always the geographically closest.
- **OSI 模型的说法 The OSI wording:** 原文说“OSI 模型，具体是网络层模型”，容易混淆：第 4 层是传输层，第 3 层才叫网络层（IP）。四层负载均衡用的 IP 地址其实来自第 3 层的头，加上第 4 层的端口。
  The lesson says "the OSI model, the network layer model specifically", which is confusing: Layer 4 is the transport layer, and Layer 3 is the network layer (IP). The IP addresses an L4 load balancer uses come from the Layer 3 header, combined with Layer 4 ports.
- **加权轮询的权重 WRR weights:** 权重一般是运维**手动配置**的静态值，大致反映机器配置，不会随实时负载变化。需要动态调整时用加权最少连接或按响应时间分配。
  Weights are usually **static values set by operators**, roughly reflecting machine size; they don't follow live load. For dynamic adjustment use weighted least connections or response-time-based balancing.
- **缺少的内容 What's missing:** 原文没讲健康检查、负载均衡器的单点故障、粘性会话和 TLS 终止，这些都是面试常问点（见第 3.3 节）。
  The lesson skips health checks, the load balancer as a single point of failure, sticky sessions and TLS termination, all common interview topics (see section 3.3).
- **资源 Resources:** Maglev 是 Google 的软件**四层**负载均衡器，用自己的一致性哈希（Maglev hashing）。开源 Nginx 支持轮询、`least_conn`、`ip_hash`、`hash` 和 `random` 等；按响应时间的 `least_time` 只在商业版 Nginx Plus 里。
  Maglev is Google's software **L4** load balancer and uses its own consistent hashing (Maglev hashing). Open-source Nginx supports round robin, `least_conn`, `ip_hash`, `hash`, `random` and more; response-time-based `least_time` is only in the commercial Nginx Plus.

## 5. 🧩 复习题 Review Questions

**Q1.** 正向代理和反向代理有什么区别？ What's the difference between a forward proxy and a reverse proxy?

> [!success]- 答案 Answer
> 正向代理代表客户端，由客户端一侧配置，对服务器隐藏客户端（公司代理）。反向代理代表服务器，由网站运营方部署，对客户端隐藏后端服务器（Nginx、CDN、负载均衡器）。
> A forward proxy acts for clients, is set up on the client side, and hides clients from servers (a corporate proxy). A reverse proxy acts for servers, is deployed by the site operator, and hides the backend servers from clients (Nginx, a CDN, a load balancer).

**Q2.** 为什么 CDN 算反向代理？ Why is a CDN a reverse proxy?

> [!success]- 答案 Answer
> 用户请求的是 CDN 的边缘服务器，以为它就是网站；CDN 代表源站返回缓存内容，未命中时才回源。用户看不到源站。
> Users send requests to the CDN's edge servers, thinking they are the site; the CDN serves cached content on the origin's behalf and only goes to the origin on a miss. Users never see the origin.

**Q3.** 请求耗时差别很大时，用轮询还是最少连接？ Round robin or least connections when request times vary a lot?

> [!success]- 答案 Answer
> 最少连接。轮询只按顺序分，慢请求可能堆在同一台服务器上；最少连接把新请求发给当前连接最少的服务器，能适应实际负载。长连接（如 WebSocket）也适合最少连接。
> Least connections. Round robin just takes turns, so slow requests can pile up on one server; least connections sends new requests to the server with the fewest open connections, adapting to real load. It also suits long-lived connections such as WebSockets.

**Q4.** 想把 `/api` 和 `/static` 分到不同服务器组，用四层还是七层？为什么？ To route `/api` and `/static` to different server pools, L4 or L7? Why?

> [!success]- 答案 Answer
> 七层。路径在 HTTP 请求里，四层负载均衡器只看 IP 和端口，而且 HTTPS 下看不到明文；七层终止 TLS 后能读到路径并按它路由。
> L7. The path is inside the HTTP request; an L4 load balancer only sees IPs and ports and, with HTTPS, can't read the plaintext. An L7 load balancer terminates TLS, reads the path and routes on it.

**Q5.** 负载均衡器本身挂了怎么办？ What if the load balancer itself fails?

> [!success]- 答案 Answer
> 不能只部署一台。常见做法：主备一对共享虚拟 IP，主挂了备接管；或多台负载均衡器放在 DNS / Anycast 后面。云服务商的负载均衡器本身就是分布式、高可用的。
> Never run just one. Common setups: an active-passive pair sharing a virtual IP, where the standby takes over; or several load balancers behind DNS / Anycast. Cloud providers' load balancers are already distributed and highly available.

**Q6.** 粘性会话有什么问题？更好的做法是什么？ What's wrong with sticky sessions, and what's better?

> [!success]- 答案 Answer
> 负载可能不均（某些用户特别活跃），服务器挂了或缩容时它上面的会话就丢了。更好的做法是让应用服务器无状态，会话放在 Redis 之类的共享存储里，或者用 JWT 由客户端携带。
> Load can become uneven (some users are very active), and a server's sessions are lost when it dies or is scaled in. It's better to keep app servers stateless and store sessions in shared storage such as Redis, or carry them in a client-side JWT.

**Q7.** 按 IP 哈希分配服务器，加一台服务器后会发生什么？ With IP-hash assignment, what happens when you add a server?

> [!success]- 答案 Answer
> 用 `hash(ip) % N` 时 N 一变，几乎所有用户都会被映射到别的服务器，缓存和会话大面积失效。一致性哈希只让大约 1/N 的键移动，见[[Consistent Hashing|一致性哈希 Consistent Hashing]]。
> With `hash(ip) % N`, changing N remaps almost every user to a different server, invalidating caches and sessions widely. Consistent hashing moves only about 1/N of the keys; see [[Consistent Hashing|Consistent Hashing]].

## 6. 🔗 相关 Related

- ⬅️ 上一篇 Previous: [[CDN|内容分发网络 CDN]]
- [[Application Architecture|应用架构 Application Architecture]]
- [[Networking Basics|网络基础 Networking Basics]]
- [[TCP and UDP|TCP 与 UDP 协议 TCP and UDP]]
- [[DNS and URLs|域名系统与 URL 基础 DNS and URLs]]
- [[HTTP|超文本传输协议 HTTP]]
- [[WebSocket|网络套接字协议 WebSocket]]
- [[📌 系统设计总览|系统设计总览 System Design Overview]]
- ➡️ 下一篇 Next: [[Consistent Hashing|一致性哈希 Consistent Hashing]]
