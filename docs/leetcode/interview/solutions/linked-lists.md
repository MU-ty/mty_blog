# 链表题解

[查看链表的解题思路与横向对比](../review.md#linked-lists) · 原笔记最后更新于 2026-11-20

## 反转链表

```cpp
#include <iostream>
using namespace std;
struct ListNode{
    int val;
    ListNode* next;
    ListNode(int x):val(x), next(nullptr){}
};

ListNode* reverseList(ListNode* head){
    ListNode* prev = nullptr;
    ListNode* curr = head;
    while(curr!=nullptr){
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    
    return prev;
}

int main(){
    int n ;
    cin>>n;
    
    ListNode* head = nullptr;
    ListNode* tail = nullptr;
    
    for(int i = 0;i <n;i++){
        int x;
        cin >> x;
        
        ListNode* node = new ListNode(x);
        if(head == nullptr) head = tail = node;
        else{
            tail->next = node;
            tail = node;
        }
    }
    head = reverseList(head);
    ListNode* p = head;
    while(p != nullptr){
        cout<<p->val;
        if(p->next != nullptr)
            cout<<" ";
        p = p->next;
    }
    cout<<endl;
    while(head != nullptr){
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
    return 0;
}
```

## 链表内指定区间反转

```cpp
#include <iostream>
#include <vector>
using namespace std;

// 1. 定义链表节点
struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

// 2. 反转链表的指定区间 [m, n]
ListNode* reverseBetween(ListNode* head, int m, int n) {
    ListNode dummy(0);
    dummy.next = head;

    ListNode* pre = &dummy;

    // 找到第 m 个节点的前一个节点
    for (int i = 1; i < m; i++) {
        pre = pre->next;
    }

    ListNode* cur = pre->next;

    // 头插法反转区间
    for (int i = 0; i < n - m; i++) {
        ListNode* next = cur->next;

        cur->next = next->next;
        next->next = pre->next;
        pre->next = next;
    }

    return dummy.next;
}

int main() {
    // ===== 在这里直接修改测试用例 =====
    vector<int> nums = {1, 2, 3, 4, 5};
    int m = 2;
    int n = 4;
    // =================================

    // 3. 构建链表
    ListNode* head = nullptr;
    ListNode* tail = nullptr;

    for (int x : nums) {
        ListNode* node = new ListNode(x);

        if (head == nullptr) {
            head = tail = node;
        } else {
            tail->next = node;
            tail = node;
        }
    }

    // 4. 调用区间反转函数
    head = reverseBetween(head, m, n);

    // 5. 输出反转后的链表
    for (ListNode* p = head; p != nullptr; p = p->next) {
        cout << p->val << " ";
    }
    cout << endl;

    // 6. 释放内存
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }

    return 0;
}
```

## 链表中的节点每k个一组翻转

```cpp
#include <iostream>
#include <vector>
using namespace std;

// 1. 定义链表节点
struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* reverseKGroup(ListNode* head, int k) {
    ListNode* cur = head;
        int count = 0;
        while (cur != NULL && count < k) {
            cur = cur->next;
            count++;
        }
        if (count < k)  return head;

        ListNode* prev = NULL;
        ListNode* curr = head;
        while (curr != cur) {
            ListNode* nextTemp = curr->next;
            curr->next = prev;
            prev = curr;
            curr = nextTemp;
        }

        head->next = reverseKGroup(cur, k);

        return prev;
}

int main() {
    // ===== 直接在这里修改测试用例 =====
    vector<int> nums = {1, 2, 3, 4, 5};
    int k = 2;
    // =================================

    // 3. 构建链表
    ListNode* head = nullptr;
    ListNode* tail = nullptr;

    for (int x : nums) {
        ListNode* node = new ListNode(x);

        if (head == nullptr) {
            head = tail = node;
        } else {
            tail->next = node;
            tail = node;
        }
    }

    // 4. 调用翻转函数
    head = reverseKGroup(head, k);

    // 5. 输出结果
    for (ListNode* p = head; p != nullptr; p = p->next) {
        cout << p->val << " ";
    }
    cout << endl;

    // 6. 释放内存
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }

    return 0;
}
```

## 合并链表

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* Merge(ListNode* pHead1, ListNode* pHead2) {
    if(pHead1 == NULL) return pHead2;
        if(pHead2 == NULL) return pHead1;

        if(pHead1->val <= pHead2->val){
            pHead1->next = Merge(pHead1->next,pHead2);
            return pHead1;
        
        }else{
            pHead2->next = Merge(pHead1,pHead2->next);
            return pHead2;
        }
}

int main() {
    // ===== 直接在这里修改测试用例 =====
    vector<int> nums1 = {1, 3, 5};
    vector<int> nums2 = {2, 4, 6};
    // =================================

    // 3. 构建第一个链表
    ListNode* head1 = nullptr;
    ListNode* tail1 = nullptr;

    for (int x : nums1) {
        ListNode* node = new ListNode(x);

        if (head1 == nullptr) {
            head1 = tail1 = node;
        } else {
            tail1->next = node;
            tail1 = node;
        }
    }

    // 4. 构建第二个链表
    ListNode* head2 = nullptr;
    ListNode* tail2 = nullptr;

    for (int x : nums2) {
        ListNode* node = new ListNode(x);

        if (head2 == nullptr) {
            head2 = tail2 = node;
        } else {
            tail2->next = node;
            tail2 = node;
        }
    }

    // 5. 合并两个链表
    ListNode* head = Merge(head1, head2);

    // 6. 输出结果
    for (ListNode* p = head; p != nullptr; p = p->next) {
        cout << p->val << " ";
    }
    cout << endl;

    // 7. 释放内存
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }

    return 0;
}
```

## 合并k个已排序的链表

### 手写小顶堆（不用优先队列）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class MinHeap {
private:
    vector<ListNode*> heap;

    void siftUp(int i) {
        while (i > 0) {
            int parent = (i - 1) / 2;

            if (heap[parent]->val <= heap[i]->val)
                break;

            swap(heap[parent], heap[i]);
            i = parent;
        }
    }

    void siftDown(int i) {
        int n = heap.size();

        while (true) {
            int left = 2 * i + 1;
            int right = 2 * i + 2;
            int smallest = i;

            if (left < n &&
                heap[left]->val < heap[smallest]->val) {
                smallest = left;
            }

            if (right < n &&
                heap[right]->val < heap[smallest]->val) {
                smallest = right;
            }

            if (smallest == i) break;

            swap(heap[i], heap[smallest]);
            i = smallest;
        }
    }

public:
    bool empty() {
        return heap.empty();
    }

    void push(ListNode* node) {
        heap.push_back(node);
        siftUp(heap.size() - 1);
    }

    ListNode* pop() {
        ListNode* result = heap[0];

        heap[0] = heap.back();
        heap.pop_back();

        if (!heap.empty()) {
            siftDown(0);
        }

        return result;
    }
};

class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        MinHeap pq;

        for (ListNode* head : lists) {
            if (head != nullptr) {
                pq.push(head);
            }
        }

        ListNode dummy(0);
        ListNode* cur = &dummy;

        while (!pq.empty()) {
            ListNode* node = pq.pop();
            if (node->next != nullptr) {
                pq.push(node->next);
            }

            cur->next = node;
            cur = cur->next;
            cur->next = nullptr;
        }

        return dummy.next;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";
    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }
    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    vector<vector<int>> nums = {
        {1, 2, 3},
        {4, 5, 6, 7}
    };
    vector<ListNode*> lists;

    for (const auto& arr : nums) {
        lists.push_back(buildList(arr));
    }

    Solution sol;
    ListNode* result = sol.mergeKLists(lists);

    printList(result);

    freeList(result);

    return 0;
}
```

### 使用优先队列

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    struct cmp {
        bool operator()(ListNode* a, ListNode* b) {
            return a->val > b->val;
        }
    };
    ListNode* mergeKLists(vector<ListNode*>& lists) {

        priority_queue<ListNode*,vector<ListNode*>,cmp> pq;

        for (ListNode* head : lists) {
            if (head != nullptr) {
                pq.push(head);
            }
        }

        ListNode dummy(0);
        ListNode* cur = &dummy;
        while (!pq.empty()) {
            ListNode* node = pq.top();
            pq.pop();

            if (node->next != nullptr) {
                pq.push(node->next);
            }

            cur->next = node;
            cur = cur->next;
        }

        cur->next = nullptr;
        return dummy.next;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << " ";
        head = head->next;
    }
    cout << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<vector<int>> nums = {
        {1, 2, 3},
        {4, 5, 6, 7},
        {0, 3, 8}
    };
    // ==============================

    vector<ListNode*> lists;

    // 构建 k 个链表
    for (const auto& arr : nums) {
        lists.push_back(buildList(arr));
    }

    Solution sol;

    // 合并链表
    ListNode* head = sol.mergeKLists(lists);

    // 输出结果
    printList(head);

    // 释放内存
    freeList(head);

    return 0;
}
```

### 使用归并排序

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};


class Solution {
public:
    ListNode* mergeTwo(ListNode* a, ListNode* b) {
        ListNode dummy(0);
        ListNode* cur = &dummy;

        while (a && b) {
            if (a->val <= b->val) {
                cur->next = a;
                a = a->next;
            } else {
                cur->next = b;
                b = b->next;
            }
            cur = cur->next;
        }

        cur->next = a ? a : b;
        return dummy.next;
    }

    ListNode* mergeKLists(vector<ListNode*>& lists) {
        int k = lists.size();
        if (k == 0) return nullptr;

        for (int step = 1; step < k; step *= 2) {
            for (int i = 0; i + step < k; i += 2 * step) {
                lists[i] = mergeTwo(lists[i],lists[i + step]);
            }
        }

        return lists[0];
    }
};


ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << " ";
        head = head->next;
    }
    cout << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<vector<int>> nums = {
        {1, 2, 3},
        {4, 5, 6, 7},
        {0, 3, 8}
    };
    // ==============================

    vector<ListNode*> lists;

    // 构建 k 个链表
    for (const auto& arr : nums) {
        lists.push_back(buildList(arr));
    }

    Solution sol;

    // 合并链表
    ListNode* head = sol.mergeKLists(lists);

    // 输出结果
    printList(head);

    // 释放内存
    freeList(head);

    return 0;
}
```

## 判断链表是否有环

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    bool hasCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;

            if (slow == fast) {
                return true;
            }
        }

        return false;
    }
};

ListNode* buildList(const vector<int>& nums, int pos) {
    if (nums.empty()) return nullptr;

    vector<ListNode*> nodes;

    for (int x : nums) {
        nodes.push_back(new ListNode(x));
    }

    // 连接所有节点
    for (int i = 0; i + 1 < (int)nodes.size(); i++) {
        nodes[i]->next = nodes[i + 1];
    }

    // pos 为 -1 表示无环
    // 否则让尾节点指向下标为 pos 的节点
    if (pos >= 0 && pos < (int)nodes.size()) {
        nodes.back()->next = nodes[pos];
    }

    return nodes[0];
}

// 4. 安全释放链表
// 已知原始节点数，避免有环导致死循环
void freeList(ListNode* head, int n) {
    for (int i = 0; i < n && head != nullptr; i++) {
        ListNode* next = head->next;
        delete head;
        head = next;
    }
}

int main() {
    vector<int> nums = {3, 2, 0, -4};
    int pos = 1;
    ListNode* head = buildList(nums, pos);
    Solution sol;
    bool result = sol.hasCycle(head);
    cout << boolalpha << result << endl;
    freeList(head, nums.size());
    return 0;
}
```

## 链表中环的入口结点

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* EntryNodeOfLoop(ListNode* pHead) {
        ListNode* slow = pHead;
        ListNode* fast = pHead;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;

            if (slow == fast) {
                ListNode* ptr = pHead;

                while (ptr != slow) {
                    ptr = ptr->next;
                    slow = slow->next;
                }

                return ptr;
            }
        }

        return nullptr;
    }
};

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums1 = {1, 2};
    vector<int> nums2 = {3, 4, 5};
    // nums1：入环前的节点
    // nums2：环中的节点
    // ==============================

    // 3. 构建链表
    vector<int> nums = nums1;
    nums.insert(nums.end(), nums2.begin(), nums2.end());

    vector<ListNode*> nodes;

    for (int x : nums) {
        nodes.push_back(new ListNode(x));
    }

    // 连接链表
    for (int i = 0; i + 1 < (int)nodes.size(); i++) {
        nodes[i]->next = nodes[i + 1];
    }

    // 让尾节点指向环的入口
    if (!nums2.empty()) {
        nodes.back()->next = nodes[nums1.size()];
    }

    ListNode* head = nodes.empty() ? nullptr : nodes[0];

    // 4. 寻找环的入口
    Solution sol;
    ListNode* result = sol.EntryNodeOfLoop(head);

    // 5. 输出结果
    if (result != nullptr) {
        cout << result->val << endl;
    } else {
        cout << "null" << endl;
    }

    // 6. 释放内存
    for (ListNode* node : nodes) {
        delete node;
    }

    return 0;
}
```

## 链表中倒数最后k个结点

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* FindKthToTail(ListNode* pHead, int k) {
        ListNode* fast = pHead;
        ListNode* slow = pHead;

        for (int i = 0; i < k; i++) {
            if (fast == nullptr) {
                return nullptr;
            }
            fast = fast->next;
        }

        while (fast != nullptr) {
            fast = fast->next;
            slow = slow->next;
        }

        return slow;
    }
};

// 构建链表
ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

// 输出链表
void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

// 释放链表
void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {1, 2, 3, 4, 5};
    int k = 2;
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    ListNode* result = sol.FindKthToTail(head, k);

    printList(result);

    freeList(head);

    return 0;
}
```

## 删除链表的倒数第k个结点

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        ListNode dummy(0);
        dummy.next = head;

        ListNode* fast = &dummy;
        ListNode* slow = &dummy;

        for (int i = 0; i < n; i++) {
            fast = fast->next;
        }

        while (fast->next != nullptr) {
            fast = fast->next;
            slow = slow->next;
        }

        ListNode* temp = slow->next;
        slow->next = temp->next;
        delete temp;

        return dummy.next;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {1, 2};
    int n = 2;
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    head = sol.removeNthFromEnd(head, n);

    printList(head);

    freeList(head);

    return 0;
}
```

## 两个链表的第一个公共结点

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* FindFirstCommonNode(
        ListNode* pHead1,
        ListNode* pHead2
    ) {
        ListNode* p1 = pHead1;
        ListNode* p2 = pHead2;

        while (p1 != p2) {
            p1 = (p1 == nullptr) ? pHead2 : p1->next;
            p2 = (p2 == nullptr) ? pHead1 : p2->next;
        }

        return p1;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

// 将公共部分连接到链表尾部
ListNode* connectList(ListNode* head, ListNode* common) {
    if (head == nullptr) return common;

    ListNode* tail = head;
    while (tail->next != nullptr) {
        tail = tail->next;
    }

    tail->next = common;
    return head;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeUntil(ListNode* head, ListNode* stop) {
    while (head != stop) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums1 = {1, 2, 3};
    vector<int> nums2 = {4, 5};
    vector<int> commonNums = {6, 7};
    // ==============================

    // 创建公共链表
    ListNode* common = buildList(commonNums);

    // 创建两个链表的非公共部分
    ListNode* head1 = buildList(nums1);
    ListNode* head2 = buildList(nums2);

    // 连接公共部分
    head1 = connectList(head1, common);
    head2 = connectList(head2, common);

    // 寻找第一个公共结点
    Solution sol;
    ListNode* result = sol.FindFirstCommonNode(head1, head2);

    // 输出公共结点及其后续节点
    printList(result);

    // 释放内存：公共部分只释放一次
    freeUntil(head1, common);
    freeUntil(head2, common);
    freeUntil(common, nullptr);

    return 0;
}
```

## 链表相加

```cpp
#include <iostream>
#include <vector>
#include <stack>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* addInList(ListNode* head1, ListNode* head2) {
        stack<int> s1, s2;

        while (head1 != nullptr) {
            s1.push(head1->val);
            head1 = head1->next;
        }

        while (head2 != nullptr) {
            s2.push(head2->val);
            head2 = head2->next;
        }

        int carry = 0;
        ListNode* result = nullptr;

        while (!s1.empty() || !s2.empty() || carry != 0) {
            int sum = carry;

            if (!s1.empty()) {
                sum += s1.top();
                s1.pop();
            }

            if (!s2.empty()) {
                sum += s2.top();
                s2.pop();
            }

            carry = sum / 10;

            // 头插法构建结果链表
            ListNode* node = new ListNode(sum % 10);
            node->next = result;
            result = node;
        }

        return result;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums1 = {9, 3, 7};
    vector<int> nums2 = {6, 3};
    // ==============================

    ListNode* head1 = buildList(nums1);
    ListNode* head2 = buildList(nums2);

    Solution sol;
    ListNode* result = sol.addInList(head1, head2);

    printList(result);

    freeList(head1);
    freeList(head2);
    freeList(result);

    return 0;
}
```

## 单链表的排序

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
private:
    ListNode* merge(ListNode* l1, ListNode* l2) {
        ListNode dummy(0);
        ListNode* tail = &dummy;

        while (l1 != nullptr && l2 != nullptr) {
            if (l1->val <= l2->val) {
                tail->next = l1;
                l1 = l1->next;
            } else {
                tail->next = l2;
                l2 = l2->next;
            }

            tail = tail->next;
        }

        tail->next = (l1 != nullptr) ? l1 : l2;

        return dummy.next;
    }

public:
    ListNode* sortInList(ListNode* head) {
        if (head == nullptr || head->next == nullptr) {
            return head;
        }

        ListNode* slow = head;
        ListNode* fast = head->next;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;
        }

        ListNode* rightHead = slow->next;
        slow->next = nullptr;

        ListNode* left = sortInList(head);
        ListNode* right = sortInList(rightHead);
        return merge(left, right);
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {4, 2, 1, 3, 5};
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    head = sol.sortInList(head);

    printList(head);

    freeList(head);

    return 0;
}
```

## 判断一个链表是否为回文结构

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
private:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = nullptr;
        ListNode* curr = head;

        while (curr != nullptr) {
            ListNode* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }

        return prev;
    }

public:
    bool isPail(ListNode* head) {
        if (head == nullptr || head->next == nullptr) {
            return true;
        }

        ListNode* slow = head;
        ListNode* fast = head;

        while (fast->next != nullptr &&
               fast->next->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;
        }

        ListNode* secondHalf = reverseList(slow->next);

        ListNode* p1 = head;
        ListNode* p2 = secondHalf;
        bool result = true;

        while (p2 != nullptr) {
            if (p1->val != p2->val) {
                result = false;
                break;
            }

            p1 = p1->next;
            p2 = p2->next;
        }

        slow->next = reverseList(secondHalf);

        return result;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {1, 2, 2, 1};
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    bool result = sol.isPail(head);

    cout << boolalpha << result << endl;

    freeList(head);

    return 0;
}
```

## 奇偶重排

```cpp
#include <iostream>
#include <vector>
using namespace std;
struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};
class Solution {
public:
    ListNode* oddEvenList(ListNode* head) {
        if (head == nullptr || head->next == nullptr) {
            return head;
        }

        ListNode* odd = head;
        ListNode* even = head->next;
        ListNode* evenHead = even;

        while (even != nullptr && even->next != nullptr) {
            odd->next = even->next;
            odd = odd->next;

            even->next = odd->next;
            even = even->next;
        }
        odd->next = evenHead;
        return head;
    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {1, 2, 3, 4, 5, 6};
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    head = sol.oddEvenList(head);

    printList(head);

    freeList(head);

    return 0;
}
```

## 删除有序链表中重复的元素-I

![配图](../../../assets/interview-notes/aa244ee5241de22f.png){ loading="lazy" }

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        if (head == nullptr) {
            return nullptr;
        }
        ListNode* fast = head->next;
        ListNode* slow = head;

        while (fast != nullptr) {
            if (fast->val == slow->val) {
                fast = fast->next;
            } else {
                slow->next = fast;
                slow = fast;
                fast = fast->next;
            }
        }
        slow->next = nullptr;
        return head;

    }
};

ListNode* buildList(const vector<int>& nums) {
    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int x : nums) {
        tail->next = new ListNode(x);
        tail = tail->next;
    }

    return dummy.next;
}

void printList(ListNode* head) {
    cout << "{";

    while (head != nullptr) {
        cout << head->val;
        if (head->next != nullptr) cout << ",";
        head = head->next;
    }

    cout << "}" << endl;
}

void freeList(ListNode* head) {
    while (head != nullptr) {
        ListNode* temp = head;
        head = head->next;
        delete temp;
    }
}

int main() {
    // ===== 直接修改测试用例 =====
    vector<int> nums = {1, 1, 2};
    // ==============================

    ListNode* head = buildList(nums);

    Solution sol;
    head = sol.deleteDuplicates(head);

    printList(head);

    freeList(head);

    return 0;
}
```

## 删除有序链表中重复的元素-Ⅱ

![配图](../../../assets/interview-notes/40f60b2e79c31b09.gif){ loading="lazy" }

```cpp
#include <bits/stdc++.h>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* deleteDuplicates(ListNode* head) {
    ListNode dummy(0);
    dummy.next = head;

    ListNode* prev = &dummy;
    ListNode* cur = head;

    while (cur != nullptr) {
        if (cur->next != nullptr &&cur->val == cur->next->val) {

            int value = cur->val;
            while (cur != nullptr && cur->val == value) {
                ListNode* temp = cur;
                cur = cur->next;
                delete temp;
            }
            prev->next = cur;
        } else {
            prev = cur;
            cur = cur->next;
        }
    }
    return dummy.next;
}

int main() {
    string s, line;
    while (getline(cin, line)) {
        s += line + " ";
    }
    bool braceInput = s.find('{') != string::npos;
    for (char& c : s) {
        if (!isdigit(c) && c != '-') {
            c = ' ';
        }
    }
    stringstream ss(s);
    vector<int> nums;
    int x;

    while (ss >> x) {
        nums.push_back(x);
    }

    // 支持两种输入格式：
    // {1,2,2} 或 n 后跟 n 个元素
    if (!braceInput && !nums.empty() &&
        nums[0] >= 0 &&
        nums[0] == (int)nums.size() - 1) {
        nums.erase(nums.begin());
    }

    ListNode dummy(0);
    ListNode* tail = &dummy;

    for (int v : nums) {
        tail->next = new ListNode(v);
        tail = tail->next;
    }

    ListNode* head = deleteDuplicates(dummy.next);

    cout << "{";
    bool first = true;

    while (head != nullptr) {
        if (!first) cout << ",";
        cout << head->val;
        first = false;

        ListNode* temp = head;
        head = head->next;
        delete temp;
    }

    cout << "}" << endl;

    return 0;
}
```
