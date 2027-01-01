---
title: "关系型数据库 SQL Databases"
aliases:
  - 关系型数据库
  - SQL
  - RDBMS
  - ACID
  - B+ 树 B+ Tree
  - 数据库索引 Database Indexing
  - 事务隔离级别 Isolation Levels
  - 乐观锁 Optimistic Concurrency Control
tags:
  - System-Design
  - Database
  - Interview-Prep
created: 2027-01-01
---
# 🐘 关系型数据库 SQL Databases

> [!abstract] 一句话总结 One-line summary
> 关系型数据库把数据存成有固定结构的表，用 **B+ 树索引**快速查找，用 **ACID 事务**保证数据正确。它是大多数系统设计的合理默认选择。
> A relational database stores data in tables with a fixed schema, finds it fast with **B+ tree indexes**, and keeps it correct with **ACID transactions**. It's a sensible default for most system designs.

## 1. 太长不看 TL;DR

- **🌳 索引 Indexes:** 树又宽又矮，三层就能装下上亿条记录，所以查一行只要读几页。代价是占空间，写入也变慢。
  The tree is wide and shallow: three levels can hold over 100 million entries, so finding a row takes a few page reads. The cost is disk space and slower writes.
- **🔗 表之间的关系 Relationships:** 用外键保证引用有效，多对多关系用一张连接表。
  Foreign keys keep references valid, and a join table models many-to-many.
- **🧪 事务 Transactions:** 原子性、一致性、隔离性、持久性，合称 ACID。
  Atomicity, consistency, isolation and durability, together known as ACID.
- **🎟️ 并发 Concurrency:** 光说“有 ACID”不够。两个人抢同一个座位时，要说清楚用条件更新、行锁还是版本号。
  "It's ACID" isn't enough. When two people want the same seat, say whether you'd use a conditional update, a row lock or a version number.

## 2. 🌳 索引与 B+ 树 Indexes and B+ Trees

普通文件也能存一百万个用户，但按用户名查找要扫描整个文件，还得自己处理并发写入和写到一半时崩溃的问题。数据库把这些都解决了。
A plain file can hold a million users too, but finding one by username means scanning it, and you'd have to handle concurrent writes and half-finished writes yourself. A database solves all of this.

```mermaid
flowchart TD
    R["Root: 2 | 5"] -->|"key < 2"| A["Leaf: 0, 1"]
    R -->|"2 ≤ key < 5"| B["Leaf: 2, 3, 4"]
    R -->|"key ≥ 5"| C["Leaf: 5, 6, 7"]
```

- **🧭 内部节点 Interior nodes:** 只存键和指针，负责指路。一个节点有 k 个子节点，就有 k − 1 个键。
  They hold only keys and pointers, to tell you which way to go. A node with k children has k − 1 keys.
- **🍃 叶子节点 Leaf nodes:** 存放所有数据，并按顺序连在一起，所以范围查询和排序很快。
  They hold all the data and are linked in sorted order, which makes range queries and sorting fast.
- **📄 节点大小 Node size:** 一个节点通常是一个磁盘页（几千字节），能放几百个键。
  A node is usually one disk page (a few kilobytes), so it fits hundreds of keys.

> [!important] 关键数字 Key numbers
> 假设每个内部节点有 500 个子节点，每个叶子有 500 条记录，三层的树就能存 500 × 500 × 500 = **1.25 亿**条。上面几层通常已在内存里，实际读盘更少。
> With 500 children per interior node and 500 entries per leaf, a three-level tree holds 500 × 500 × 500 = **125 million** entries. The top levels are usually cached in memory, so real disk reads are even fewer.

| 结构 Structure | 数据在哪 Where the data lives | 特点 Notes |
| --- | --- | --- |
| 二叉搜索树 Binary search tree | 每个节点 Every node | 最多两个子节点，树很高，读盘次数多 At most two children, so it's tall and needs many disk reads |
| 普通的 B 树 B-tree | 每个节点 Every node | 节点很宽，但内部节点也要放数据 Wide nodes, but interior nodes hold data too |
| 改进的 B+ 树 B+ tree | 只在叶子 Leaves only | 更宽更矮，范围扫描快 Wider and shallower, with fast range scans |

**叶子里存什么 What a leaf stores:** 在 MySQL（InnoDB）里，主键树的叶子就是**行本身**，二级索引的叶子存主键，再用它查一次主键树。在 Postgres 里，索引的叶子存**指向行的指针**，行放在另外的地方（堆）。
In MySQL (InnoDB), the primary key tree's leaves are **the rows themselves**; a secondary index's leaves store the primary key, which is then looked up in the primary key tree. In Postgres, index leaves store **pointers to rows** kept elsewhere (the heap).

### 2.1 🔢 联合索引 Composite Indexes

按 `(UserId, CreatedAt)` 建索引，数据先按用户排，再按日期排，所以**列的顺序很重要**：
An index on `(UserId, CreatedAt)` sorts by user first, then by date, so **column order matters**:

| 查询 Query | 有用吗 Does it help? | 原因 Why |
| --- | --- | --- |
| 某个用户的预订，按日期排序 One user's bookings, sorted by date | ✅ | 相邻且已排好序 Next to each other and already sorted |
| 某个用户的所有预订 All of one user's bookings | ✅ | 用到最左边的列 Uses the leftmost column |
| 某一天的所有预订 Every booking on one day | ❌ | 分散在整个索引里 Spread over the whole index |

> [!tip] 面试怎么说 What to say in an interview
> 先说查询，再说索引：“我们按用户加载预订，按日期排序，所以我会在用户 ID 和日期上建联合索引。”不要只说“加些索引让它更快”。
> Start with the query, then name the index: "We load bookings by user, sorted by date, so I'd add an index on the user ID and the date." Don't just say "I'll add some indexes to make it fast".

> [!warning] 为什么不给每一列都建索引 Why not index every column
> 每个索引都占磁盘空间，每次插入都要更新所有索引，更新和删除也可能变慢。只给经常用来查找、连接或排序的列建索引。
> Each index takes disk space, every insert has to update all of them, and updates and deletes can slow down too. Index only the columns you often search, join or sort by.

## 3. 🔗 表、键与连接 Tables, Keys, and Joins

```sql
CREATE TABLE People (
    PhoneNumber varchar(20) PRIMARY KEY,
    Name varchar(100)
);

CREATE TABLE Homes (
    PhoneNumber varchar(20) PRIMARY KEY,
    Address varchar(255),
    FOREIGN KEY (PhoneNumber) REFERENCES People(PhoneNumber)
);
```

- **🔑 主键 Primary key:** 唯一标识一行，可以由一列或多列组成。实际项目里用**自动生成、不会变的编号**，不要用电话号码，因为用户会换号。
  Uniquely identifies a row, using one or more columns. In real projects use a **generated ID that never changes**, not a phone number, because people change theirs.
- **🪝 外键 Foreign key:** 引用的行必须存在，否则数据库拒绝写入。这里它同时是主键，所以每人最多一个住址，也可以没有。
  The referenced row must exist, or the database rejects the write. Here it's also the primary key, so each person has at most one home, and may have none.
- **📞 电话用文本存 Store phone numbers as text:** 它可能以 0 或加号开头，而且很多十位号码超出了普通整数的范围。
  They can start with 0 or a plus sign, and many 10-digit numbers don't fit in a regular int.

### 3.1 🤝 连接 Joins

```sql
SELECT People.Name, Homes.Address
FROM People
JOIN Homes ON People.PhoneNumber = Homes.PhoneNumber;
```

| 类型 Type | 返回 Returns | 没有住址的人 Someone with no home |
| --- | --- | --- |
| 内连接 `JOIN` Inner join | 只有两边都匹配的行 Only rows that match on both sides | 不出现 Left out |
| 左连接 `LEFT JOIN` Left join | 左表所有行 Every row from the left table | 出现，地址为空 Included, with a `NULL` address |

### 3.2 ❤️ 多对多 Many-to-Many

一个用户能点赞很多帖子，一个帖子也能被很多用户点赞。加一张**连接表**，每个赞占一行：
One user can like many posts, and one post can be liked by many users. Add a **join table** with one row per like:

```sql
CREATE TABLE Likes (
    UserId int,
    PostId int,
    PRIMARY KEY (UserId, PostId),
    FOREIGN KEY (UserId) REFERENCES Users(Id),
    FOREIGN KEY (PostId) REFERENCES Posts(Id)
);
```

- **🚫 防止重复 No duplicates:** 联合主键让同一个用户不能给同一个帖子点两次赞。关注、群成员和标签也用这个模式。
  The composite key stops a user from liking the same post twice. Followers, group members and tags use the same pattern.
- **🔍 反向查询 The reverse query:** 这个主键适合查“某用户赞过什么”。要查“谁赞了这个帖子”，还需要一个以帖子 ID 开头的索引。
  This key suits "what has this user liked?". For "who liked this post?", you also need an index that starts with the post ID.
- **📊 反规范化 Denormalization:** 热门帖子每次都数一遍赞太慢，常见做法是在帖子上多存一个 `LikeCount`。读更快，但要同时维护两处，最好放在同一个事务里更新。点赞极多时，这一行会变成写入热点。
  Counting likes on every load is slow for a popular post, so it's common to also store a `LikeCount` on the post. Reads get faster, but there are now two places to keep in sync, ideally in the same transaction. Under very heavy liking, that one row becomes a write hotspot.

## 4. 🧪 ACID 事务 ACID Transactions

事务是一组 SQL 操作，被当成**一个整体**来执行。
A transaction is a group of SQL operations treated as **a single unit**.

| 特性 Property | 保证 Guarantee | 常见实现 Typical mechanism |
| --- | --- | --- |
| 原子性 Atomicity | 要么全部生效，要么全部不生效 All changes happen, or none do | 回滚 Rollback |
| 一致性 Consistency | 从一个合法状态到另一个合法状态 Moves from one valid state to another | 约束，加上正确的应用逻辑 Constraints, plus correct application logic |
| 隔离性 Isolation | 并发事务互不干扰 Concurrent transactions don't interfere | 锁和多版本（MVCC） Locks and multiversioning (MVCC) |
| 持久性 Durability | 提交后即使崩溃也不丢 Committed changes survive a crash | 预写日志 Write-ahead log |

### 4.1 ⚛️ 原子性 Atomicity

```sql
BEGIN;
UPDATE Accounts SET Balance = Balance - 500 WHERE Name = 'Alice';
UPDATE Accounts SET Balance = Balance + 500 WHERE Name = 'Bob';
COMMIT;
```

如果在两次更新之间崩溃，数据库重启后会撤销第一次更新，钱不会凭空消失。
If the database crashes between the two updates, it undoes the first one on restart, so the money doesn't vanish.

### 4.2 💾 持久性 Durability

数据库先把改动写进**预写日志（WAL）**，落盘后才回复提交成功，之后再慢慢更新数据表。顺序追加一个文件，比到处改磁盘页快得多。崩溃后重放日志就能恢复。
The database first writes changes to a **write-ahead log (WAL)** and confirms the commit once the log is on disk; the tables are updated later. Appending to one file is much faster than updating pages all over the disk. After a crash, it replays the log.

它防的是崩溃，防不了磁盘损坏；那需要其他机器上的副本。
This protects against crashes, not a dead disk; for that you need copies on other machines.

### 4.3 🚧 隔离性 Isolation

**脏读 Dirty read:** 读到了别的事务还没提交的数据。例如 Alice 有 \$1000，转账事务先扣了 \$500 但没提交；存款事务读到 \$500，加上 \$200 后写回 \$700。转账随后回滚，余额本应是 \$1200，少了 \$500。
Reading data another transaction hasn't committed. Say Alice has \$1000 and a transfer takes \$500 without committing; a deposit reads \$500, adds \$200 and writes \$700. The transfer then rolls back, so her balance should be \$1200, but \$500 is missing.

SQL 标准定义了四个隔离级别，越严格通常越慢：
The SQL standard defines four isolation levels; stricter usually means slower:

| 级别 Level | 脏读 Dirty read | 不可重复读 Non-repeatable read | 幻读 Phantom read |
| --- | --- | --- | --- |
| 读未提交 Read uncommitted | 可能 Possible | 可能 Possible | 可能 Possible |
| 读已提交 Read committed | 防止 Prevented | 可能 Possible | 可能 Possible |
| 可重复读 Repeatable read | 防止 Prevented | 防止 Prevented | 标准允许 Allowed by the standard |
| 可串行化 Serializable | 防止 Prevented | 防止 Prevented | 防止 Prevented |

- **🔁 不可重复读 Non-repeatable read:** 同一个事务里两次读同一行，结果不同。
  Reading the same row twice in one transaction gives different values.
- **👻 幻读 Phantom read:** 同一个条件查两次，多出或少了一些行。
  Running the same query twice returns extra or missing rows.
- **🏁 可串行化 Serializable:** 结果等同于事务按某个顺序一个接一个执行，但它们实际上仍可以重叠。
  The result matches running the transactions one after another in some order, though they can still overlap in time.
- **🔬 实际更严格 Stricter in practice:** Postgres 的可重复读也能防止幻读；InnoDB 用快照和间隙锁防住了大部分。
  Postgres's repeatable read also prevents phantoms; InnoDB prevents most of them with snapshots and gap locks.
- **⚙️ 默认级别 Defaults:** Postgres 默认读已提交，MySQL（InnoDB）默认可重复读。
  Postgres defaults to read committed, and MySQL (InnoDB) to repeatable read.

> [!warning] 默认级别防不住丢失更新 The defaults don't stop lost updates
> 两个事务都读到 \$1000，各自在应用代码里计算再写回，后写的会覆盖先写的。让数据库在一条语句里完成计算就能避免：`SET Balance = Balance + 200`。
> Two transactions both read \$1000, do the math in application code and write back, so the later write overwrites the earlier one. Avoid this by doing the math in one statement: `SET Balance = Balance + 200`.

### 4.4 ✅ 一致性 Consistency

用主键、外键、`NOT NULL` 和 `CHECK (Balance >= 0)` 这类约束来定义什么是“合法”，违反约束的写入会被拒绝。但数据库只能执行你告诉它的规则：扣了 Alice 的钱却忘了加给 Bob，并不违反任何约束。
Constraints such as primary keys, foreign keys, `NOT NULL` and `CHECK (Balance >= 0)` define what "valid" means, and writes that break them are rejected. But the database only enforces the rules you give it: taking money from Alice and forgetting to add it to Bob breaks no constraint.

> [!note] 和 CAP 里的 C 不一样 Not the C in CAP
> 在 ACID 里，一致性指数据满足你定义的规则。在 CAP 里，它指数据有多个副本时，每次读取都能看到最新的写入。
> In ACID, consistency means the data satisfies your rules. In CAP, it means every read sees the latest write, even when the data has several copies.

## 5. 🎟️ 抢同一个座位 Two People Want the Same Seat

只要数量有限（票、酒店房间、库存），面试官就常会追问并发。Alice 和 Bob 同时点击购买 12 号座位，三种做法：
Whenever something is limited (tickets, hotel rooms, stock), expect a follow-up on concurrency. Alice and Bob both click "Buy" on seat 12; there are three approaches:

**① 条件更新 Conditional update:** 检查和写入放在一条语句里，最简单，通常先考虑它。
Put the check and the write in one statement. It's the simplest, so usually consider it first.

```sql
UPDATE Seats SET Status = 'sold', Buyer = 'Alice'
WHERE Id = 12 AND Status = 'available';
-- 1 row: success; 0 rows: already taken
```

**② 悲观锁 Pessimistic locking:** 先锁住这一行，别人要等你提交。
Lock the row first; anyone else who wants to lock it waits until you commit.

```sql
BEGIN;
SELECT Status FROM Seats WHERE Id = 12 FOR UPDATE;
-- if Status is not 'available': ROLLBACK and stop
UPDATE Seats SET Status = 'sold', Buyer = 'Alice' WHERE Id = 12;
COMMIT;
```

**③ 乐观锁 Optimistic concurrency control:** 读取时记下版本号，只有版本没变才保存。改了零行就说明别人抢先了，重新读取再试。
Remember the version when you read, and save only if it hasn't changed. Zero rows changed means someone got there first, so read again and retry.

```sql
UPDATE Seats SET Status = 'sold', Buyer = 'Alice', Version = Version + 1
WHERE Id = 12 AND Version = 5;
```

| 做法 Approach | 适合 Best when | 代价 Cost |
| --- | --- | --- |
| 条件更新 Conditional update | 条件能写进一条语句 The check fits in one statement | 复杂逻辑写不进去 Can't express complex logic |
| 悲观锁 Pessimistic locking | 冲突频繁 Conflicts are common | 其他人要等，还可能死锁 Others wait, and deadlocks are possible |
| 乐观锁 Optimistic control | 冲突很少，或读和写之间隔得久 Conflicts are rare, or there's a long gap between read and write | 冲突多时要反复重试 Many retries when conflicts are common |

> [!example] 付款时保留座位 Holding the seat during checkout
> 用户填卡号要几分钟，不要一直占着数据库锁。常见做法是在 Redis 里存一个十分钟后过期的键来保留座位，用 `SET key user NX EX 600` 保证只有第一个人能写入。最终卖出时仍要在数据库里检查，因为 Redis 可能丢了这个键，付款也可能拖到保留过期之后。
> Typing in a card number takes minutes, so don't hold a database lock that long. A common approach is a Redis key that expires after ten minutes, set with `SET key user NX EX 600` so only the first person gets it. Still check in the database when the seat is sold, because Redis may lose the key or the payment may finish after the hold expires.

## 6. 🔎 全文搜索 Full-Text Search

普通索引按文本的**开头**排序，找不到中间的词，所以 `LIKE '%puppy%'` 用不上它。可以逐步升级：
A normal index sorts by how the text **starts**, so it can't find a word in the middle, and `LIKE '%puppy%'` can't use it to seek. Step up gradually:

1. 先用 Postgres 自带的全文索引。它记录每个词出现在哪些行，就像书后的索引，对很多应用已经够用。
   Start with Postgres's built-in full-text index. It tracks which rows each word appears in, like the index at the back of a book, and is enough for many apps.
2. 搜索是产品核心，需要容错拼写或更好的排序时，再加 Elasticsearch 这样的搜索引擎。代价是多了一份要同步的数据。
   Add a search engine like Elasticsearch when search is central to the product and needs typo tolerance or better ranking. The cost is a second copy of the data to keep in sync.
3. 同步可以用变更数据捕获（CDC）：Debezium 读取 Postgres 的变更，发到 Kafka，再更新搜索引擎。搜索结果会有短暂延迟。
   Sync with change data capture (CDC): Debezium reads changes from Postgres and sends them to Kafka, and a consumer updates the search engine. Search results will lag slightly.

## 7. 🎤 面试怎么用 Using It in an Interview

- **✅ 默认选它 Make it the default:** 先选 Postgres 这样的关系型数据库，然后说出主要的表、每行用什么标识，以及表之间怎么关联。
  Start with a relational database like Postgres, then name the main tables, what identifies each row and how they connect.
- **⚖️ 说清代价 Name the cost:** 每次写入都有额外开销，事务有时要互相等待。数据分散到多台机器后，这些保证更难做到，这也是 NoSQL 出现的原因之一。
  Every write does extra work, and transactions sometimes wait for each other. The guarantees get much harder once data spans many machines, which is one reason NoSQL exists.

## 8. ⚠️ 对课程原文的澄清 Clarifications to the Lesson Text

- **表不一定存在 B+ 树里 Tables aren't always B+ trees:** 原文说大多数 SQL 数据库用 B+ 树存数据。InnoDB 的表是这样；Postgres 的表是无序的堆，只有索引用 B 树（结构上接近 B+ 树）。
  The lesson says most SQL databases keep their data in a B+ tree. InnoDB tables do; Postgres tables are unordered heaps, and only the indexes are B-trees (structured much like B+ trees).
- **叶子装不下那么多行 Leaves hold fewer full rows:** 每个叶子 500 条适合只存键和指针的索引。InnoDB 主键树的叶子存整行，一页往往只有几十到一两百行，所以三层装得更少，但大表通常也只要三到四层。
  500 entries per leaf fits an index of keys and pointers. InnoDB's primary key leaves store whole rows, often only tens to a couple hundred per page, so three levels hold less, though big tables still usually need just three or four.
- **旧版本的检查约束 CHECK in older MySQL:** MySQL 从 8.0.16 起才真正执行 `CHECK` 约束，更早的版本会接受这个语法但忽略它。
  MySQL has enforced `CHECK` constraints only since 8.0.16; earlier versions accept the syntax but ignore it.
- **出错不一定自动回滚 Errors don't always roll back:** 原文说提交前出错，数据库会撤销所有改动。崩溃或断开连接时是这样。但一条语句报错时，Postgres 会让整个事务失败，MySQL 通常只撤销那一条语句。应用应该捕获错误并明确执行 `ROLLBACK`。
  The lesson says the database undoes everything if something fails before the commit. That's true for a crash or a lost connection. But when one statement errors, Postgres fails the whole transaction, while MySQL usually undoes only that statement. Catch the error and run `ROLLBACK` explicitly.
- **只避免脏读还不够 Avoiding the dirty read isn't enough:** 原文说存款事务可以改读上次提交的 \$1000。如果转账后来**成功**了，写回 \$1200 就会抹掉这笔扣款。安全的做法是在一条语句里计算，或者先锁住这一行。
  The lesson says the deposit could read the last committed \$1000 instead. If the transfer then **succeeds**, writing \$1200 erases the withdrawal. The safe fix is doing the math in one statement or locking the row first.
- **可重复读的差别 Repeatable read differs:** 原文说两种默认级别都可能互相覆盖更新，这没错。但如果把 Postgres 调到可重复读，它会发现冲突并报错，由应用重试；InnoDB 的可重复读不会。
  The lesson is right that both defaults allow overwritten updates. But if you raise Postgres to repeatable read, it detects the conflict and returns an error for the app to retry; InnoDB's repeatable read doesn't.
- **联合索引的例外 Composite index exception:** 较新的 MySQL（8.0.13 起）和 Postgres（18 起）有时能“跳跃扫描”，跳过最左边的列，但通常只在那一列的不同值很少时才划算。面试时仍按最左列规则回答。
  Newer MySQL (8.0.13+) and Postgres (18+) can sometimes "skip scan" past the leftmost column, but it usually pays off only when that column has few distinct values. Stick to the leftmost-column rule in interviews.
- **中间匹配也有索引 Indexes for middle matches:** 普通 B 树索引确实帮不上 `LIKE '%puppy%'`，但 Postgres 的 `pg_trgm` 扩展提供三元组索引，可以加速这种查询。
  A normal B-tree index can't help `LIKE '%puppy%'`, but Postgres's `pg_trgm` extension offers trigram indexes that can speed it up.
- **补充的内容 What was added:** 粘贴的原文缺少部分互动内容，条件更新、`FOR UPDATE` 和隔离级别对照表是这里补上的。
  The pasted lesson was missing some interactive parts; the conditional update, `FOR UPDATE` and the isolation level table were added here.

## 9. 🧩 复习题 Review Questions

**Q1.** 为什么数据库用 B+ 树，而不用二叉搜索树？ Why do databases use B+ trees instead of binary search trees?

> [!success]- 答案 Answer
> 每个节点占一个磁盘页，能放几百个键，所以树很矮，查一行只要读几页。叶子按顺序相连，范围查询也快。二叉树高得多，可能要读几十次。
> Each node fills a disk page and holds hundreds of keys, so the tree is shallow and a lookup reads only a few pages. Linked, sorted leaves also make range queries fast. A binary tree is far taller and could need dozens of reads.

**Q2.** 有了 `(UserId, CreatedAt)` 索引，为什么按日期查所有预订还是慢？ With an index on `(UserId, CreatedAt)`, why is finding all bookings on a date still slow?

> [!success]- 答案 Answer
> 索引先按用户排序，同一天的预订分散在各个用户下面。要支持这个查询，需要一个以日期开头的索引。
> The index sorts by user first, so bookings from one day are scattered across users. That query needs an index that starts with the date.

**Q3.** 数据库怎么做到提交后不丢数据？ How does a database keep committed data after a crash?

> [!success]- 答案 Answer
> 它先把改动写入预写日志并落盘，再确认提交。崩溃后重放日志。磁盘损坏则要靠其他机器上的副本。
> It writes changes to the write-ahead log on disk before confirming the commit, then replays the log after a crash. Surviving a dead disk takes copies on other machines.

**Q4.** 用了事务，为什么两个人还可能买到同一个座位？ Why can two people still buy the same seat even with transactions?

> [!success]- 答案 Answer
> 在默认隔离级别下，两个事务都能先读到“可用”，然后各自写入。要用条件更新、`FOR UPDATE` 行锁或版本号，让第二个人失败或等待。
> At the default isolation levels, both transactions can read "available" and then both write. Use a conditional update, a `FOR UPDATE` row lock or a version number so the second buyer fails or waits.

**Q5.** 乐观锁和悲观锁怎么选？ How do you choose between optimistic and pessimistic locking?

> [!success]- 答案 Answer
> 冲突少时用乐观锁，不用等待，偶尔重试。冲突频繁时用悲观锁，避免大量重试，但事务要短，以免别人等太久。
> Use optimistic when conflicts are rare: no waiting, just an occasional retry. Use pessimistic when they're common, to avoid many retries, but keep transactions short so others don't wait long.

**Q6.** 怎么设计 Instagram 的点赞？ How would you model likes on Instagram?

> [!success]- 答案 Answer
> 用一张连接表 `Likes`，主键是 `(UserId, PostId)`，再加一个以 `PostId` 开头的索引。热门帖子可以另存一个 `LikeCount`，用原子自增更新。
> Use a `Likes` join table with the primary key `(UserId, PostId)`, plus an index that starts with `PostId`. For popular posts, also store a `LikeCount` and update it with an atomic increment.

## 10. 🔗 相关 Related

- ⬅️ 上一篇 Previous: [[Consistent Hashing|一致性哈希 Consistent Hashing]]
- [[Caching|缓存 Caching]]
- [[API Design|API 设计 API Design]]
- [[Design Requirements|设计需求 Design Requirements]]
- [[二叉树 Binary Tree|二叉树 Binary Tree]]
- [[📌 系统设计总览|系统设计总览 System Design Overview]]
