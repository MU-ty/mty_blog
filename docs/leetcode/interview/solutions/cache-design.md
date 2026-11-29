# 缓存结构与系统设计题解

[查看缓存结构与系统设计的解题思路与横向对比](../review.md#cache-design) · 原笔记最后更新于 2026-11-20

## 1、缓存结构

1. **底层数据结构**：哈希表、双向链表、队列、最小堆、环形数组。
2. **容量淘汰策略**：FIFO、LRU、LFU、MRU、Random、CLOCK、SLRU、2Q、ARC、TinyLFU。
3. **过期与读写模式**：TTL（过期策略）、Cache-Aside、Read-Through、Write-Through、Write-Back（不属于容量淘汰策略）。

| 方案    | 淘汰谁                           | 常见底层结构                | 命中/查找        | 插入/更新     | 淘汰       | 特点                             |
| ------- | -------------------------------- | --------------------------- | ---------------- | ------------- | ---------- | -------------------------------- |
| FIFO    | 最早插入的                       | 队列+哈希表                 | 平均 O(1)        | 平均 O(1)     | O(1)       | 简单，忽略使用热度               |
| LRU     | 最久没有使用的                   | 哈希表+双向链表             | 平均 O(1)        | 平均 O(1)     | O(1)       | 高频面试题，可能受顺序扫描污染   |
| LFU     | 使用次数最低的；同频次用 LRU     | 哈希表+多个频次链表         | 平均 O(1)        | 平均 O(1)     | O(1)       | 考虑长期热度，新热点适应可能较慢 |
| MRU     | 最近使用的                       | 哈希表+双向链表             | 平均 O(1)        | 平均 O(1)     | O(1)       | 小众场景，不是默认推荐           |
| Random  | 随机一个                         | 哈希表+数组                 | 平均 O(1)        | 平均 O(1)     | 平均 O(1)  | 开销低，效果不稳定               |
| CLOCK   | 扫到引用位为 0 的项              | 环形数组+引用位+哈希表      | 平均 O(1)        | 最坏 O(n)     | 最坏 O(n)  | Second Chance，近似 LRU          |
| TTL     | 到期的键（不是容量淘汰规则）     | 哈希表+过期时间；可配堆     | 平均 O(1) 懒检查 | 平均 O(1)     | 按过期机制 | 通常结合 LRU/LFU 使用            |
| SLRU    | 先淘汰试用区旧项                 | 两个 LRU 链表+哈希表        | 平均 O(1)        | 平均 O(1)     | O(1)       | 将短期访问与长期热点分开         |
| 2Q      | 队列及热区中的候选项             | FIFO + LRU + 可能的幽灵队列 | 依实现           | 依实现        | 依实现     | 缓解顺序扫描污染                 |
| ARC     | 自适应平衡近期性与频率           | 多个 LRU 列表+幽灵列表      | 通常平均 O(1)    | 通常平均 O(1) | 通常 O(1)  | 实现复杂                         |
| TinyLFU | 使用频率估计决定新项是否值得进入 | 近似频率草图 + 缓存窗口     | 依实现           | 依实现        | 依实现     | 常用于高性能缓存设计             |

> 上表的 O(1) 哈希操作是**平均情况**。各策略的实际性能还受到容量、锁竞争、扫描行为、实现常数和过期清理的影响。

### ①**LRU：最近最少使用缓存**

- `unordered_map<Key, list::iterator>`：O(1) 平均时间定位结点。
- `list<pair<Key,Value>>`：在头部表示最近使用，在尾部表示最久未使用。
- `get`：查到之后 `splice` 到表头。
- `put`：存在则更新并移动到头部；不存在且满了则删除尾部，再加入头部。
- **为什么不用数组？** 数组中间移动位置通常需要 O(n)；双向链表已知迭代器时能够 O(1) 删除/移动。
- 易错点：`capacity=0`；更新已有 key 是否算访问；迭代器失效；`get(-1)` 哨兵与真实值冲突。

**题目：** 设计一个容量为 `capacity` 的 LRU 缓存，支持：

- `get(key)`：获取对应值，不存在返回 -1，成功访问后刷新使用顺序。

- `put(key, value)`：插入或更新。容量已满时，淘汰最久未使用的键。

```cpp
#include <bits/stdc++.h>
using namespace std;

class LRUCache {
private:
    int capacity;

    // 链表头部：最近使用
    // 链表尾部：最久未使用
    list<pair<int, int>> cache;

    unordered_map<int,
        list<pair<int, int>>::iterator> mp;

public:
    LRUCache(int cap) : capacity(cap) {}

    int get(int key) {
        if (mp.find(key) == mp.end())
            return -1;

        auto it = mp[key];

        // 移动到链表头部
        cache.splice(cache.begin(), cache, it);

        return it->second;
    }

    void put(int key, int value) {
        if (capacity <= 0) return;

        // 已存在：更新并移动到头部
        if (mp.count(key)) {
            auto it = mp[key];
            it->second = value;
            cache.splice(cache.begin(), cache, it);
            return;
        }

        // 缓存已满：淘汰尾部
        if ((int)cache.size() == capacity) {
            int oldKey = cache.back().first;
            mp.erase(oldKey);
            cache.pop_back();
        }

        // 插入新的缓存
        cache.push_front({key, value});
        mp[key] = cache.begin();
    }
};

int main() {
    int capacity, q;
    cin >> capacity >> q;

    LRUCache cache(capacity);

    while (q--) {
        string op;
        cin >> op;

        if (op == "put") {
            int key, value;
            cin >> key >> value;
            cache.put(key, value);
        }
        else if (op == "get") {
            int key;
            cin >> key;
            cout << cache.get(key) << '\n';
        }
    }

    return 0;
}
```

**面试关键：** `unordered_map` 负责快速定位节点，`list` 负责快速调整访问顺序。`splice()` 可以在 O(1) 时间内移动链表节点，不需要删除后重新创建。

### ②**LFU：最不经常使用缓存**

- `key -> {value, freq, iterator}` 找到键的频率和链表位置。
- `freq -> list<key>` 维护同频次键的最近访问顺序。
- `minFreq` 保存当前最小频率。
- `get`：对应 freq 加 1，转移到新的频次链表头部。
- `put`：容量满时，从 `minFreq` 对应链表的**尾部**删除；新键 freq=1，minFreq 重置为 1。
- 易错点：相同频率如何决胜；老频次链表变空时如何更新 `minFreq`；更新已有键是否增加频率。

**题目：** 设计 LFU 缓存，优先淘汰访问频次最低的键。如果多个键频次相同，淘汰其中最久未使用的键。

关键是三种数据：

![配图](../../../assets/interview-notes/4d464cd8d4418c06.png){ loading="lazy" }

```cpp
#include <bits/stdc++.h>
using namespace std;

class LFUCache {
private:
    struct Node {
        int value;
        int freq;
        list<int>::iterator it;
    };

    int capacity;
    int minFreq = 0;

    unordered_map<int, Node> data;

    // 频次 -> 该频次下的 key 链表
    // 头部最近使用，尾部最久未使用
    unordered_map<int, list<int>> freqList;

    // 使用一次 key：频次增加 1
    void touch(int key) {
        auto it = data.find(key);
        int freq = it->second.freq;

        // 从原频次链表中删除
        freqList[freq].erase(it->second.it);

        // 原频次链表为空
        if (freqList[freq].empty()) {
            freqList.erase(freq);

            if (minFreq == freq) {
                minFreq++;
            }
        }

        // 加入新频次链表头部
        int newFreq = freq + 1;
        freqList[newFreq].push_front(key);

        it->second.freq = newFreq;
        it->second.it = freqList[newFreq].begin();
    }

public:
    LFUCache(int cap) : capacity(cap) {}

    int get(int key) {
        if (!data.count(key)) return -1;

        int value = data[key].value;

        touch(key);

        return value;
    }

    void put(int key, int value) {
        if (capacity <= 0) return;

        // 已有 key：更新值和使用频次
        if (data.count(key)) {
            data[key].value = value;
            touch(key);
            return;
        }

        // 容量满：淘汰最低频次中的 LRU
        if ((int)data.size() == capacity) {
            int oldKey = freqList[minFreq].back();

            freqList[minFreq].pop_back();

            if (freqList[minFreq].empty()) {
                freqList.erase(minFreq);
            }

            data.erase(oldKey);
        }

        // 新元素访问频次为 1
        minFreq = 1;

        freqList[1].push_front(key);

        data[key] = {
            value,
            1,
            freqList[1].begin()
        };
    }
};

int main() {
    int capacity, q;
    cin >> capacity >> q;

    LFUCache cache(capacity);

    while (q--) {
        string op;
        cin >> op;

        if (op == "put") {
            int key, value;
            cin >> key >> value;
            cache.put(key, value);
        }
        else if (op == "get") {
            int key;
            cin >> key;
            cout << cache.get(key) << '\n';
        }
    }

    return 0;
}
```

### ③**FIFO 与 LRU 淘汰结果比较**

#### **FIFO 核心实现**

可以使用 `queue + unordered_map`，其中 `get()` 不刷新队列顺序。

```cpp
class FIFOCache {
private:
    int capacity;
    queue<int> q;
    unordered_map<int, int> mp;

public:
    FIFOCache(int cap) : capacity(cap) {}

    int get(int key) {
        if (!mp.count(key)) return -1;
        return mp[key];
    }

    void put(int key, int value) {
        if (capacity <= 0) return;

        if (mp.count(key)) {
            mp[key] = value;
            return;
        }

        if ((int)mp.size() == capacity) {
            mp.erase(q.front());
            q.pop();
        }

        q.push(key);
        mp[key] = value;
    }
};
```

这个 FIFO 实现中，更新已存在键只修改值，不改变其最初的入队位置。

### ④**TTL + LRU 联合缓存**

- 懒过期：每次读取时比较 `steady_clock::now()` 和截止时间。简单，但过期键若长期不访问，仍占用内存。
- 主动过期：后台任务定期扫描到期条目；可以使用最小堆管理最早到期条目，额外维护版本号以规避覆盖更新后的旧定时项。
- TTL 与 LRU/LFU **可以叠加**：一个决定“过期了没有”，另一个决定“缓存满了淘汰谁”。

这道题比普通 LRU 更接近真实缓存系统设计。

**题目：** 在 LRU 的基础上增加过期机制，每个缓存键都有自己的 TTL。读取时如果已过期，则返回 -1，并移除该条目。

这里采用可控时间戳，方便 ACM 测试。

#### **核心数据结构**

```
struct Entry {
    int value;
    long long expireAt;
    list<int>::iterator it;
};
```

相比普通 LRU，需要额外维护 `expireAt`（过期时间）。

完整实现如下：

```cpp
#include <bits/stdc++.h>
using namespace std;

class TTLLRUCache {
private:
    struct Entry {
        int value;
        long long expireAt;
        list<int>::iterator it;
    };

    int capacity;
    list<int> order;
    unordered_map<int, Entry> mp;

    void removeKey(
        unordered_map<int, Entry>::iterator it
    ) {
        order.erase(it->second.it);
        mp.erase(it);
    }

public:
    TTLLRUCache(int cap) : capacity(cap) {}

    // now 表示当前时间，单位毫秒
    int get(int key, long long now) {
        auto it = mp.find(key);

        if (it == mp.end()) return -1;

        // 已经过期：删除
        if (now >= it->second.expireAt) {
            removeKey(it);
            return -1;
        }

        // 未过期：刷新 LRU 顺序
        order.splice(order.begin(),
                     order, it->second.it);

        return it->second.value;
    }

    void put(int key, int value,
             long long ttl, long long now) {

        auto it = mp.find(key);

        if (ttl <= 0 || capacity <= 0) {
            if (it != mp.end()) removeKey(it);
            return;
        }

        long long expireAt = now + ttl;

        if (it != mp.end()) {
            it->second.value = value;
            it->second.expireAt = expireAt;

            order.splice(order.begin(),
                         order, it->second.it);
            return;
        }

        // 纯懒过期：满容量时直接淘汰 LRU
        if ((int)mp.size() == capacity) {
            int oldKey = order.back();
            order.pop_back();
            mp.erase(oldKey);
        }

        order.push_front(key);
        mp[key] = {
            value,
            expireAt,
            order.begin()
        };
    }

    // 可选：主动扫描所有过期项
    int sweep(long long now) {
        int removed = 0;

        for (auto it = mp.begin(); it != mp.end();) {
            if (now >= it->second.expireAt) {
                order.erase(it->second.it);
                it = mp.erase(it);
                removed++;
            } else {
                ++it;
            }
        }

        return removed;
    }

    int size() const {
        return mp.size();
    }
};

int main() {
    int capacity, q;
    cin >> capacity >> q;

    TTLLRUCache cache(capacity);

    while (q--) {
        string op;
        cin >> op;

        if (op == "put") {
            int k, v;
            long long ttl, now;
            cin >> k >> v >> ttl >> now;
            cache.put(k, v, ttl, now);
        }
        else if (op == "get") {
            int k;
            long long now;
            cin >> k >> now;
            cout << cache.get(k, now) << '\n';
        }
        else if (op == "size") {
            cout << cache.size() << '\n';
        }
        else if (op == "sweep") {
            long long now;
            cin >> now;
            cout << cache.sweep(now) << '\n';
        }
    }

    return 0;
}
```

#### **什么是懒过期？**

懒过期指的是：缓存条目到期之后，**不会立即从内存中消失，而是在访问它时才检查并删除**。

例如：

1. `put(1,100)`，TTL 为 5 毫秒。

2. 之后一直不访问 key=1。

3. 经过 100 毫秒后，key=1 虽然已经失效，但仍可能保存在哈希表和链表中。

这会引发两个问题：

- **无效内存占用：** 过期条目仍占用存储空间。

- **有效容量浪费：** 如果过期条目位于 LRU 头部，而有效条目位于尾部，新插入数据可能优先淘汰有效条目。

不过本实现有固定容量限制，所以物理条目数不会超过 `capacity`，并不是无限制的内存泄漏。

可以通过定期扫描、容量满时清理过期条目，或者维护过期时间小根堆来缓解。

![配图](../../../assets/interview-notes/5a754bcbe2bc544a.png){ loading="lazy" }

以上 `get/put` 的 O(1) 仅针对这里的纯懒过期实现。

### ⑤**Cache-Aside：先更新数据库，再删除缓存**

这道题更偏向 **后端开发、Redis 面试和系统设计**。

Cache-Aside（旁路缓存）不是一种淘汰策略，而是一种应用读写数据库和缓存的模式。

**1. 正常读取流程**

![配图](../../../assets/interview-notes/c8786ce7496dfb8d.png){ loading="lazy" }

**2. 更新流程**

正确的典型顺序是：

```
// 1. 更新数据库并提交事务
database.update(key, newValue);

// 2. 删除缓存，让下次读取重新加载
redis.del(key);
```

为什么不是先写缓存再更新数据库？

因为数据库通常才是权威数据源。如果缓存先更新，而后续数据库事务失败，就会造成两边数据不一致。

**3. 可运行的 Cache-Aside 模拟代码**

下面使用两个哈希表模拟数据库和缓存。`race` 命令用于确定性模拟并发交错，不需要真正创建线程。

```cpp
#include <bits/stdc++.h>
using namespace std;

class CacheAside {
private:
    unordered_map<int, int> db;
    unordered_map<int, int> cache;

public:
    // 读：先缓存，未命中再数据库
    int get(int key) {
        if (cache.count(key)) {
            return cache[key];
        }

        if (!db.count(key)) {
            return -1;
        }

        int value = db[key];
        cache[key] = value;
        return value;
    }

    // 写：先更新数据库，再删除缓存
    void update(int key, int value) {
        db[key] = value;
        cache.erase(key);
    }

    // 模拟并发竞态：
    // A 读取旧 DB，B 更新并删除缓存，
    // A 最后才回填旧值
    void simulateRace(int key, int newValue) {
        cache.erase(key);

        int oldValue = db.at(key); // A 读取旧值

        update(key, newValue);      // B 更新并删缓存

        cache[key] = oldValue;      // A 迟到的回填
    }

    void show(int key) {
        cout << "DB=" << db[key]
             << " Cache=" << cache[key] << '\n';
    }
};

int main() {
    int q;
    cin >> q;

    CacheAside service;

    while (q--) {
        string op;
        cin >> op;

        if (op == "update") {
            int k, v;
            cin >> k >> v;
            service.update(k, v);
        }
        else if (op == "get") {
            int k;
            cin >> k;
            cout << service.get(k) << '\n';
        }
        else if (op == "race") {
            int k, v;
            cin >> k >> v;
            service.simulateRace(k, v);
        }
        else if (op == "show") {
            int k;
            cin >> k;
            service.show(k);
        }
    }

    return 0;
}
```

这里的代码只用于模拟操作顺序，真实数据库和 Redis 的并发访问需要额外的同步机制。

**4. Cache-Aside 并发不一致风险**

这是这道题最重要的面试考点。

![配图](../../../assets/interview-notes/6920a077c478d7d1.png){ loading="lazy" }

也就是说，**先更新数据库、再删除缓存，是常见的合理策略，但并不能彻底消除并发竞态。**

常见解决或缓解方法包括：

- 为缓存设置合理 TTL，限制脏数据持续时间。

- 使用延迟双删，降低某些读写交错的影响，但无法保证强一致。

- 对回填操作引入版本号检查及原子写入，防止旧数据覆盖新版本。

- 通过按 Key 串行化、可靠删除重试或事务 Outbox，提高关键数据的正确性。

### ⑥CLOCK 第二次机会算法

一个环形数组中，每个缓存条目有 `referenced` 位。命中时置为 1。需要淘汰时：

1. 从时钟指针开始；引用位为 1，则清零并跳过。
2. 遇到引用位为 0 的条目，替换它。
3. 指针循环向前。

它不是精确 LRU：可能经历多次扫描，单次替换最坏 O(n)。

## 2、系统中的缓存模式（不等于淘汰结构）

| 模式                    | 读取                       | 写入                    | 常见考点                    |
| ----------------------- | -------------------------- | ----------------------- | --------------------------- |
| Cache-Aside（旁路缓存） | 先缓存，未命中查 DB 并回填 | 更新 DB 后删除缓存      | 并发一致性、双删、延迟重试  |
| Read-Through            | 缓存层自动负责回源读取     | 另外约定                | 数据装载由缓存层封装        |
| Write-Through           | 从缓存取/读穿透            | 同步更新缓存和后端      | 写延迟较高，一致性路径明确  |
| Write-Back/Write-Behind | 缓存层提供数据             | 先写缓存，再异步刷新 DB | 性能与丢数据/顺序保证的权衡 |
