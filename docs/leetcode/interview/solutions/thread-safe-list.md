# 线程安全链表题解

[查看线程安全链表的解题思路与横向对比](../review.md#thread-safe-list) · 原笔记最后更新于 2026-11-20

实现一个线程安全的单链表 `ThreadSafeList`，支持：

![配图](../../../assets/interview-notes/4331a653f9fa3e9f.png){ loading="lazy" }

核心要求：多个线程同时调用这些接口，不能出现数据竞争、链表断裂、节点重复释放等问题。

我们需要三个核心成员：

```cpp
struct Node {
    int val;
    unique_ptr<Node> next;
};

unique_ptr<Node> head;
Node* tail;
mutex mtx;
```

它们分别负责：

- `head`：链表头节点，拥有链表节点的所有权。

- `tail`：尾节点指针，不拥有节点。

- `mtx`：互斥锁，保护整个链表。

结构如下：

![配图](../../../assets/interview-notes/156cee2f3ba56b21.png){ loading="lazy" }

```cpp
#include <bits/stdc++.h>
using namespace std;

class ThreadSafeList {
private:
    struct Node {
        int val;
        unique_ptr<Node> next;

        Node(int x) : val(x), next(nullptr) {}
    };

    unique_ptr<Node> head;
    Node* tail = nullptr;

    int len = 0;

    // 保护链表的互斥锁
    mutable mutex mtx;

public:
    // 头插法
    void push_front(int x) {
        lock_guard<mutex> lock(mtx);

        auto node = make_unique<Node>(x);
        Node* p = node.get();

        node->next = move(head);
        head = move(node);

        if (tail == nullptr) {
            tail = p;
        }

        len++;
    }

    // 尾插法
    void push_back(int x) {
        lock_guard<mutex> lock(mtx);

        auto node = make_unique<Node>(x);
        Node* p = node.get();

        if (tail == nullptr) {
            head = move(node);
        } else {
            tail->next = move(node);
        }

        tail = p;
        len++;
    }

    // 删除头节点
    bool pop_front(int& x) {
        lock_guard<mutex> lock(mtx);

        if (!head) return false;

        x = head->val;

        head = move(head->next);

        if (!head) {
            tail = nullptr;
        }

        len--;
        return true;
    }

    // 删除指定元素（删除第一次出现的节点）
    bool remove(int x) {
        lock_guard<mutex> lock(mtx);

        Node* prev = nullptr;
        unique_ptr<Node>* cur = &head;

        while (*cur && (*cur)->val != x) {
            prev = cur->get();
            cur = &((*cur)->next);
        }

        if (!*cur) return false;

        // 判断是否删除尾节点
        bool isTail = (cur->get() == tail);

        // 删除当前节点，接上后面的链表
        *cur = move((*cur)->next);

        if (isTail) {
            tail = prev;
        }

        len--;
        return true;
    }

    // 查找元素
    bool contains(int x) const {
        lock_guard<mutex> lock(mtx);

        Node* cur = head.get();

        while (cur) {
            if (cur->val == x) {
                return true;
            }
            cur = cur->next.get();
        }

        return false;
    }

    // 获取长度
    int size() const {
        lock_guard<mutex> lock(mtx);
        return len;
    }

    // 获取链表快照
    vector<int> to_vector() const {
        lock_guard<mutex> lock(mtx);

        vector<int> ans;
        Node* cur = head.get();

        while (cur) {
            ans.push_back(cur->val);
            cur = cur->next.get();
        }

        return ans;
    }
};

// 多线程测试
int main() {
    ThreadSafeList lst;

    const int THREADS = 4;
    const int N = 10000;

    vector<thread> workers;

    // 4 个线程同时插入
    for (int i = 0; i < THREADS; i++) {
        workers.emplace_back([&lst, i]() {
            for (int j = 0; j < N; j++) {
                lst.push_back(i * N + j);
            }
        });
    }

    // 等待所有线程结束
    for (auto& t : workers) {
        t.join();
    }

    cout << lst.size() << '\n';

    cout << lst.contains(12345) << '\n';

    int x;
    lst.pop_front(x);

    cout << lst.size() << '\n';

    return 0;
}
```

###### **为什么使用 lock_guard？**

核心代码：

```
lock_guard<mutex> lock(mtx);
```

它有两个特点：

1. 构造时自动加锁。

2. 离开作用域时自动解锁。

例如：

```
void push_back(int x) {
    lock_guard<mutex> lock(mtx);

    // 临界区
    // 修改链表
}
```

即使函数中间发生异常，锁也会自动释放。

这叫 RAII（资源获取即初始化）。

###### **为什么不用手动 unlock？**

不推荐：

```
mtx.lock();

if (head == nullptr) {
    return; // 忘记 unlock 就出问题了
}

mtx.unlock();
```

推荐：

```
lock_guard<mutex> lock(mtx);
```

面试时一定要说出 RAII。

###### **为什么不直接返回 Node？**

例如：

```
Node* find(int x);
```

即使查找时加锁，函数返回后锁就释放了。

其他线程可能立刻删除这个节点，调用者拿到的指针就变成悬空指针。

所以这里使用：

```
bool contains(int x);
```

或者：

```
vector<int> to_vector();
```

返回独立的数据副本，而不是内部节点指针。

###### **可能继续追问的 6 个问题**

| 面试问题                         | 回答要点                             |
| -------------------------------- | ------------------------------------ |
| mutex 和 spinlock 区别？         | mutex 阻塞等待，spinlock 忙等待      |
| mutex 和 shared_mutex 区别？     | shared_mutex 支持多读单写            |
| lock_guard 和 unique_lock 区别？ | unique_lock 支持延迟加锁、手动解锁等 |
| 什么是死锁？                     | 多线程相互等待对方持有的锁           |
| 如何提高并发性能？               | 缩小锁粒度、读写锁、分段锁           |
| 这个链表能保证无锁并发吗？       | 不能，它是加锁的线程安全链表         |

还有两个细节值得记住：

- `unique_ptr` 负责节点所有权和自动释放，避免手动 `delete` 带来的内存管理错误。

- 析构函数不能与其他线程的成员函数调用并发执行。销毁对象之前，必须先停止并 `join()` 所有使用它的线程。

###### **进阶：如果面试官要求提高并发性能**

当前版本采用的是一把全局互斥锁：

```
mutex mtx;
```

这意味着读操作也会互相阻塞。

可以考虑：

```
#include <shared_mutex>

mutable shared_mutex mtx;
```

然后：

```
// 读操作
shared_lock<shared_mutex> lock(mtx);

// 写操作
unique_lock<shared_mutex> lock(mtx);
```

这样多个读线程可以同时访问链表，但写操作仍然需要独占锁。

注意：`shared_mutex` 不保证一定比 `mutex` 快，读写竞争、锁开销和公平性都需要考虑。
