# 堆、栈、队列题解

[查看堆、栈、队列的解题思路与横向对比](../review.md#heaps-stacks-queues) · 原笔记最后更新于 2026-11-20

## **用两个栈实现队列**

![配图](../../../assets/interview-notes/81cb7f859f7ccfe4.png){ width="456" loading="lazy" }

```cpp
#include <bits/stdc++.h>
using namespace std;

class MyQueue {
private:
    stack<int> stack1;
    stack<int> stack2;
public:
    void push(int x) {
        stack1.push(x);
    }
    int pop() {
        // stack2 为空时，将 stack1 的元素全部倒入 stack2
        if (stack2.empty()) {
            while (!stack1.empty()) {
                stack2.push(stack1.top());
                stack1.pop();
            }
        }

        int ans = stack2.top();
        stack2.pop();

        return ans;
    }
};

int main() {
    int n;
    cin >> n;

    MyQueue q;
    vector<int> res;

    for (int i = 0; i < n; i++) {
        string op;
        cin >> op;

        if (op.substr(0, 3) == "PSH") {
            // PSH1、PSH2 等，提取数字
            int x = stoi(op.substr(3));
            q.push(x);
        }
        else if (op == "POP") {
            res.push_back(q.pop());
        }
    }

    for (int i = 0; i < (int)res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }

    cout << endl;

    return 0;
}
```

## **包含min函数的栈**

```cpp
#include <iostream>
#include <stack>
#include <string>
#include <algorithm>
using namespace std;

class MinStack {
private:
    stack<int> s1;        
    stack<int> minStack; 

public:
    void push(int value) {
        s1.push(value);

        if (minStack.empty()) {
            minStack.push(value);
        } else {
            minStack.push(min(value, minStack.top()));
        }
    }

    void pop() {
        s1.pop();
        minStack.pop();
    }
    int top() {
        return s1.top();
    }
    int min() {
        return minStack.top();
    }
};

int main() {
    int n;
    cin >> n;

    MinStack s;

    for (int i = 0; i < n; i++) {
        string op;
        cin >> op;

        if (op.substr(0, 3) == "PSH") {
            int x = stoi(op.substr(3));
            s.push(x);
        }
        else if (op == "POP") {
            s.pop();
        }
        else if (op == "TOP") {
            cout << s.top() << endl;
        }
        else if (op == "MIN") {
            cout << s.min() << endl;
        }
    }

    return 0;
}
```

## **有效括号序列**

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isValid(string s) {
    stack<char> st;

    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        }
        else {
            if (st.empty()) {
                return false;
            }

            char top = st.top();

            if ((c == ')' && top == '(') ||
                (c == ']' && top == '[') ||
                (c == '}' && top == '{')) {
                st.pop();
            }
            else {
                return false;
            }
        }
    }
    return st.empty();
}

int main() {
    string s;
    getline(cin, s);

    if (isValid(s)) {
        cout << "true" << endl;
    } else {
        cout << "false" << endl;
    }

    return 0;
}
```

## **滑动窗口的最大值**

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> maxInWindows(vector<int>& nums, int k) {
    vector<int> res;

    int n = nums.size();

    if (k <= 0 || k > n) {
        return res;
    }
    deque<int> dq;
    for (int i = 0; i < n; i++) {
        // 1. 移除已经滑出窗口的下标
        while (!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }

        // 2. 维护单调递减队列
        while (!dq.empty() && nums[dq.back()] <= nums[i]) {
            dq.pop_back();
        }

        // 3. 当前元素下标入队
        dq.push_back(i);

        // 4. 窗口形成后，记录最大值
        if (i >= k - 1) {
            res.push_back(nums[dq.front()]);
        }
    }

    return res;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    int k;
    cin >> k;

    vector<int> ans = maxInWindows(nums, k);

    for (int i = 0; i < (int)ans.size(); i++) {
        if (i > 0) cout << " ";
        cout << ans[i];
    }

    cout << endl;

    return 0;
}
```

这道题的核心不是普通队列，而是单调队列。

- 求滑动窗口最大值：维护单调递减队列。

- 求滑动窗口最小值：维护单调递增队列。

## **最小的K个数**

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> GetLeastNumbers_Solution(vector<int>& input, int k) {
    vector<int> res;

    if (k <= 0 || k > (int)input.size()) {
        return res;
    }

    // 大顶堆：堆顶是最大的元素
    priority_queue<int> pq;

    for (int x : input) {
        if ((int)pq.size() < k) {
            pq.push(x);
        }
        else if (x < pq.top()) {
            pq.pop();
            pq.push(x);
        }
    }

    // 提取堆中最小的 K 个数
    res.resize(k);

    for (int i = k - 1; i >= 0; i--) {
        res[i] = pq.top();
        pq.pop();
    }

    return res;
}

int main() {
    int n, k;
    cin >> n;

    vector<int> input(n);

    for (int i = 0; i < n; i++) {
        cin >> input[i];
    }

    cin >> k;

    vector<int> ans = GetLeastNumbers_Solution(input, k);

    for (int i = 0; i < (int)ans.size(); i++) {
        if (i > 0) cout << " ";
        cout << ans[i];
    }

    cout << endl;

    return 0;
}
```

- 找最小 K 个数：维护大小为 K 的大顶堆。

- 找最大 K 个数：维护大小为 K 的小顶堆。

口诀：要找最小的 K 个，就让最大的那个待在堆顶，随时准备被替换。

## **寻找第K大**

```cpp
#include <bits/stdc++.h>
using namespace std;

int findKth(vector<int>& a, int n, int K) {
    // 第 K 大转换为升序排列后的下标
    int target = n - K;

    int left = 0, right = n - 1;

    while (left <= right) {
        int pivot = a[left + (right - left) / 2];

        int lt = left;
        int i = left;
        int gt = right;

        while (i <= gt) {
            if (a[i] < pivot) {
                swap(a[lt], a[i]);
                lt++;
                i++;
            }
            else if (a[i] > pivot) {
                swap(a[i], a[gt]);
                gt--;
            }
            else {
                i++;
            }
        }

        if (target < lt) {
            right = lt - 1;
        }
        else if (target > gt) {
            left = gt + 1;
        }
        else {
            return a[target];
        }
    }

    return -1;
}

int main() {
    int n, K;
    cin >> n;

    vector<int> a(n);

    for (int i = 0; i < n; i++) {
        cin >> a[i];
    }

    cin >> K;

    cout << findKth(a, n, K) << endl;

    return 0;
}
```

![配图](../../../assets/interview-notes/775c35d9cb463e1f.png){ loading="lazy" }

找第 K 大，先转换为 `n-K`；小的放左边，大的放右边，相等放中间；只进入目标所在的区间，不需要完整排序。

## **数据流中的中位数**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    // 大顶堆：保存较小的一半
    priority_queue<int> left;
    // 小顶堆：保存较大的一半
    priority_queue<int, vector<int>, greater<int>> right;

public:
    void Insert(int num) {
        left.push(num);
        right.push(left.top());
        left.pop();
        if (right.size() > left.size()) {
            left.push(right.top());
            right.pop();
        }
    }

    double GetMedian() {
        if (left.size() > right.size()) {
            return left.top();
        }
        return ((double)left.top() + right.top()) / 2.0;
    }
};

int main() {
    int n;
    cin >> n;

    Solution s;

    cout << fixed << setprecision(2);

    for (int i = 0; i < n; i++) {
        int num;
        cin >> num;
        s.Insert(num);
        if (i > 0) cout << " ";
        cout << s.GetMedian();
    }

    cout << endl;

    return 0;
}
```

大顶堆存小的一半，小顶堆存大的一半；数量差最多为 1，奇数取左顶，偶数取双顶平均

## **表达式求值**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int index = 0;

    int calculate(string& s) {
        stack<int> st;
        int num = 0;
        char op = '+';

        while (index < (int)s.size()) {
            char c = s[index++];

            if (c >= '0' && c <= '9') {
                num = num * 10 + (c - '0');
            }

            if (c == '(') {
                num = calculate(s);
            }

            if (c == '+' || c == '-' || c == '*' ||c == ')' || index == (int)s.size()) {

                if (op == '+') {
                    st.push(num);
                }
                else if (op == '-') {
                    st.push(-num);
                }
                else if (op == '*') {
                    int x = st.top();
                    st.pop();
                    st.push(x * num);
                }

                num = 0;
                op = c;

                if (c == ')') {
                    break;
                }
            }
        }

        int result = 0;

        while (!st.empty()) {
            result += st.top();
            st.pop();
        }

        return result;
    }

    int solve(string s) {
        index = 0;

        if (s.empty()) {
            return 0;
        }

        return calculate(s);
    }
};

int main() {
    string s;

    getline(cin, s);

    Solution solution;

    cout << solution.solve(s) << endl;

    return 0;
}
```

加法入正数，减法入负数，乘法立即算，括号递归算，最后栈求和
