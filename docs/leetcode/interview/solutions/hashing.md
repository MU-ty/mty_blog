# 哈希题解

[查看哈希的解题思路与横向对比](../review.md#hashing) · 原笔记最后更新于 2026-11-20

## **两数之和**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        unordered_map<int, int> mp;

        for (int i = 0; i < numbers.size(); i++) {
            int com = target - numbers[i];
            if (mp.find(com) != mp.end()) {
                return {mp[com] + 1, i + 1};
            }
            mp[numbers[i]] = i;
        }

        return {};
    }
};

int main() {
    int n, target;
    cin >> n;

    vector<int> numbers(n);

    for (int i = 0; i < n; i++) {
        cin >> numbers[i];
    }

    cin >> target;

    Solution solution;

    vector<int> res = solution.twoSum(numbers, target);

    if (res.empty()) {
        cout << "-1 -1" << endl;
    } else {
        cout << res[0] << " " << res[1] << endl;
    }

    return 0;
}
```

**遍历当前数，计算补数，哈希查找，没找到就存入**

## **数组中出现次数超过一半的数字**

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> numbers(n);

    for (int i = 0; i < n; i++) {
        cin >> numbers[i];
    }

    int candidate = 0;
    int count = 0;
    // 摩尔投票算法
    for (int num : numbers) {
        if (count == 0) {
            candidate = num;
        }

        if (num == candidate) {
            count++;
        } else {
            count--;
        }
    }

    cout << candidate << endl;

    return 0;
}
```

- count 为 0：更换候选人。

- 遇到候选人：count++。

- 遇到其他数字：count--。

- 最后留下的就是众数。

这道题是哈希表、排序、摩尔投票三种思路中的经典优化题，面试优先写摩尔投票，达到 \(O(n)\) 时间、\(O(1)\) 额外空间

## **数组中只出现一次的两个数字**

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    int x = 0;

    // 1. 所有数字异或
    for (int i = 0; i < n; i++) {
        cin >> nums[i];
        x ^= nums[i];
    }

    // 2. 找到 x 中最低位的 1
    int mask = x & (-x);

    // 3. 根据这一位是否为 1，将数字分成两组
    int a = 0, b = 0;

    for (int num : nums) {
        if (num & mask) {
            a ^= num;
        } else {
            b ^= num;
        }
    }

    // 4. 按升序输出
    if (a > b) {
        swap(a, b);
    }

    cout << a << " " << b << endl;

    return 0;
}
```

1. 全部异或，得到两个数的异或结果。

2. 提取最低位的 1：`x & (-x)`。

3. 根据这一位进行分组。

4. 两组分别异或，得到两个答案。

5. 排序输出。

## **缺失的第一个正整数**

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    // 将数字 x 放到下标 x-1 的位置
    for (int i = 0; i < n; i++) {
        while (nums[i] >= 1 && nums[i] <= n &&
               nums[nums[i] - 1] != nums[i]) {

            swap(nums[i], nums[nums[i] - 1]);
        }
    }

    // 找到第一个位置不正确的数字
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) {
            cout << i + 1 << endl;
            return 0;
        }
    }

    // 1~n 全部存在
    cout << n + 1 << endl;

    return 0;
}
```

数字 x 放下标 x-1，非法数字跳过，重复数字不交换，最后扫描第一个不匹配的位置

## **三数之和**

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> nums(n);
    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    sort(nums.begin(), nums.end());
    vector<vector<int>> res;
    //固定第一个数
    for (int i = 0; i < n - 2; i++) {

        //跳过重复数字
        if (i > 0 && nums[i] == nums[i - 1]) {
            continue;
        }

        //最小的数都大于0，不可能凑出0
        if (nums[i] > 0) {
            break;
        }

        int left = i + 1;
        int right = n - 1;

        //双指针寻找另外两个数
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];

            if (sum == 0) {
                res.push_back({
                    nums[i], nums[left], nums[right]
                });

                left++;
                right--;

                //跳过重复数字
                while (left < right &&
                       nums[left] == nums[left - 1]) {
                    left++;
                }

                while (left < right &&
                       nums[right] == nums[right + 1]) {
                    right--;
                }

            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }

    if (res.empty()) {
        cout << "[]" << endl;
    } else {
        for (auto& v : res) {
            cout << v[0] << " "
                 << v[1] << " "
                 << v[2] << endl;
        }
    }

    return 0;
}
```

先排序，固定一个数，左右双指针；小了左移，大了右移，相等记录并去重
