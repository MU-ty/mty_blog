# 贪心题解

[查看贪心的解题思路与横向对比](../review.md#greedy) · 原笔记最后更新于 2026-11-20

## **分糖果问题**

```cpp
#include <bits/stdc++.h>
using namespace std;

int candy(vector<int>& arr) {
    int n = arr.size();
    if (n == 0) return 0;
    vector<int> candies(n, 1);
    for (int i = 1; i < n; i++) {
        if (arr[i] > arr[i - 1]) {
            candies[i] = candies[i - 1] + 1;
        }
    }
    for (int i = n - 2; i >= 0; i--) {
        if (arr[i] > arr[i + 1]) {
            candies[i] = max(candies[i],candies[i + 1] + 1);
        }
    }
    int sum = 0;
    for (int x : candies) {
        sum += x;
    }
    return sum;
}

int main() {
    int n;
    cin >> n;

    vector<int> arr(n);

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }
    cout << candy(arr) << endl;

    return 0;
}
```

**先全部给一颗，左到右看左边，右到左看右边，更新糖果取最大，最后求和。**

## **主持人调度（二）**

```cpp
#include <bits/stdc++.h>
using namespace std;

int minimumNumberOfHost(int n, vector<vector<int>>& startEnd) {
    sort(startEnd.begin(), startEnd.end());

    //小根堆：保存主持人当前活动的结束时间
    priority_queue<int, vector<int>, greater<int>> pq;
    for (int i = 0; i < n; i++) {
        int start = startEnd[i][0];
        int end = startEnd[i][1];
        if (!pq.empty() && pq.top() <= start) {
            pq.pop();
        }
        pq.push(end);
    }
    //堆的最终大小就是最少需要的主持人数
    return pq.size();
}

int main() {
    int n;
    cin >> n;

    vector<vector<int>> startEnd(n, vector<int>(2));

    for (int i = 0; i < n; i++) {
        cin >> startEnd[i][0] >> startEnd[i][1];
    }

    cout << minimumNumberOfHost(n, startEnd) << endl;

    return 0;
}
```

**按照开始时间排序，小根堆保存结束时间；能复用就弹出，不能复用就新增，最后返回堆大小。**
