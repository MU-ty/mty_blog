# 双指针与滑动窗口题解

[查看双指针与滑动窗口的解题思路与横向对比](../review.md#two-pointers) · 原笔记最后更新于 2026-11-20

## **合并两个有序的数组**

```cpp
#include <bits/stdc++.h>
using namespace std;
void merge(int A[], int m, int B[], int n) {
    int p1 = m - 1;
    int p2 = n - 1;
    int p = m + n - 1;

    while (p2 >= 0) {

        if (p1 >= 0 && A[p1] > B[p2]) {
            A[p--] = A[p1--];
        }
        else {
            A[p--] = B[p2--];
        }
    }
}

int main() {
    int m, n;
    cin >> m >> n;

    vector<int> A(m + n);
    vector<int> B(n);

    for (int i = 0; i < m; i++) {
        cin >> A[i];
    }

    for (int i = 0; i < n; i++) {
        cin >> B[i];
    }

    merge(A.data(), m, B.data(), n);

    for (int i = 0; i < m + n; i++) {
        if (i > 0) cout << " ";
        cout << A[i];
    }

    cout << endl;

    return 0;
}
```

**三个指针指向末尾，比较大小，大的放到 A 后面；B 没处理完就继续，B 处理完直接结束。**

## **判断是否为回文字符串**

```cpp
#include <bits/stdc++.h>
using namespace std;

bool judge(string str) {
    int left = 0;
    int right = (int)str.size() - 1;
    while (left < right) {
        if (str[left] != str[right]) {
            return false;
        }

        left++;
        right--;
    }
    return true;
}

int main() {
    string str;
    getline(cin, str);

    cout << (judge(str) ? "true" : "false") << endl;

    return 0;
}
```

**左右指针向中间，遇到不同直接返回 false，走到中间就是 true。**

## **合并区间**

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Interval {
    int start;
    int end;

    Interval(int s, int e) : start(s), end(e) {}
};

vector<Interval> merge(vector<Interval>& intervals) {
    vector<Interval> ans;

    if (intervals.empty()) {
        return ans;
    }

    sort(intervals.begin(), intervals.end(),
         [](const Interval& a, const Interval& b) {
             return a.start < b.start;
         });

    ans.push_back(intervals[0]);

    for (int i = 1; i < (int)intervals.size(); i++) {

        if (intervals[i].start <= ans.back().end) {

            ans.back().end = max(ans.back().end,intervals[i].end);

        } else {
            ans.push_back(intervals[i]);
        }
    }

    return ans;
}

int main() {
    int n;
    cin >> n;

    vector<Interval> intervals;

    for (int i = 0; i < n; i++) {
        int start, end;
        cin >> start >> end;

        intervals.emplace_back(start, end);
    }

    vector<Interval> ans = merge(intervals);
    for (const auto& interval : ans) {
        cout << interval.start << " "
             << interval.end << "\n";
    }

    return 0;
}
```

**先按左端点排序，当前起点小于等于上一区间终点就合并，否则直接加入答案。**

## **最小覆盖子串**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string minWindow(string S, string T) {
        if (T.empty() || S.size() < T.size()) {
            return "";
        }

        int need[128] = {0};

        // 统计 T 中每个字符需要出现的次数
        for (unsigned char c : T) {
            need[c]++;
        }

        int left = 0;
        int right = 0;
        int count = T.size();

        int start = 0;
        int minLen = INT_MAX;

        while (right < (int)S.size()) {

            // 1. 右指针扩大窗口
            unsigned char c = S[right];

            if (need[c] > 0) {
                count--;
            }

            need[c]--;
            right++;

            // 2. 当前窗口包含 T 的全部字符
            while (count == 0) {

                // 更新最短覆盖子串
                if (right - left < minLen) {
                    minLen = right - left;
                    start = left;
                }

                // 3. 左指针缩小窗口
                unsigned char d = S[left];

                need[d]++;

                if (need[d] > 0) {
                    count++;
                }

                left++;
            }
        }

        // 没有找到合法子串
        if (minLen == INT_MAX) {
            return "";
        }

        return S.substr(start, minLen);
    }
};

int main() {
    string S, T;

    getline(cin, S);
    getline(cin, T);

    Solution solution;

    cout << solution.minWindow(S, T) << '\n';

    return 0;
}
```

**右指针扩张找齐字符，左指针收缩寻找最短；缺少字符就继续扩张，覆盖完整就尝试收缩。**

## **反转字符串**

```cpp
#include <bits/stdc++.h>
using namespace std;

string solve(string str) {
    int n = str.length();

    int left = 0;
    int right = n - 1;

    while (left < right) {
        swap(str[left], str[right]);

        left++;
        right--;
    }

    return str;
}

int main() {
    string str;

    // 支持读取空字符串和包含空格的字符串
    getline(cin, str);
    cout << solve(str) << endl;
    return 0;
}
```

**左右指针两头走，交换字符再收缩，指针相遇就结束。**

## **最长无重复子数组**

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxLength(vector<int>& arr) {
    int left = 0;
    int maxLen = 0;

    // 记录当前窗口中的元素
    unordered_set<int> window;

    // 右指针不断向右移动
    for (int right = 0; right < (int)arr.size(); right++) {

        // 如果当前元素已经存在，缩小窗口
        while (window.count(arr[right])) {
            window.erase(arr[left]);
            left++;
        }

        // 将当前元素加入窗口
        window.insert(arr[right]);

        // 更新最长无重复子数组长度
        maxLen = max(maxLen, right - left + 1);
    }

    return maxLen;
}

int main() {
    int n;
    cin >> n;

    vector<int> arr(n);

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << maxLength(arr) << endl;

    return 0;
}
```

**右指针扩张，重复就收缩；去掉重复后更新最长长度。**

## **盛水最多的容器**

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxArea(vector<int>& height) {
    int n = height.size();
    int left = 0;
    int right = n - 1;
    int ans = 0;
    while (left < right) {
        int h = min(height[left], height[right]);
        int width = right - left;
        int area = h * width;
        ans = max(ans, area);
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }

    return ans;
}

int main() {
    int n;
    cin >> n;

    vector<int> height(n);

    for (int i = 0; i < n; i++) {
        cin >> height[i];
    }

    cout << maxArea(height) << endl;

    return 0;
}
```

**面积等于短板乘宽度，宽度越来越小，只有移动短板，才可能找到更大的面积**

## 接雨水

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<long long> arr(n);

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    int left = 0;
    int right = n - 1;

    long long leftMax = 0;
    long long rightMax = 0;
    long long ans = 0;

    while (left <= right) {

        if (arr[left] <= arr[right]) {

            if (arr[left] >= leftMax) {
                leftMax = arr[left];
            } else {
                ans += leftMax - arr[left];
            }

            left++;

        } else {

            if (arr[right] >= rightMax) {
                rightMax = arr[right];
            } else {
                ans += rightMax - arr[right];
            }

            right--;
        }
    }

    cout << ans << '\n';

    return 0;
}
```

**接雨水 = 双指针 + 左右最大值 + 处理较矮的一侧。**
