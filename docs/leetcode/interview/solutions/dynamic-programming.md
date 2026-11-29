# 动态规划题解

[查看动态规划的解题思路与横向对比](../review.md#dynamic-programming) · 原笔记最后更新于 2026-11-20

## **斐波那契数列**

```cpp
#include <bits/stdc++.h>
using namespace std;

int Fibonacci(int n) {
    // 前两项都是 1
    if (n <= 2) {
        return 1;
    }
    int a = 1;
    int b = 1;
    // 从第 3 项开始计算
    for (int i = 3; i <= n; i++) {
        int c = a + b;

        a = b;
        b = c;
    }

    return b;
}

int main() {
    int n;
    cin >> n;

    cout << Fibonacci(n) << endl;

    return 0;
}
```

**前两项为 1，后面每一项等于前两项之和；三个变量不断向前滚动**

## **跳台阶**

```cpp
#include <bits/stdc++.h>
using namespace std;

int jumpFloor(int number) {
    if (number == 1) {
        return 1;
    }

    if (number == 2) {
        return 2;
    }

    int a = 1;
    int b = 2;

    for (int i = 3; i <= number; i++) {
        int c = a + b;

        a = b;
        b = c;
    }

    return b;
}

int main() {
    int n;
    cin >> n;

    cout << jumpFloor(n) << endl;

    return 0;
}
```

**跳到第 n 级，最后一步不是跳 1 级，就是跳 2 级，所以把前两级的方案数相加**

## **最小花费爬楼梯**

```cpp
#include <bits/stdc++.h>
using namespace std;

int minCostClimbingStairs(vector<int>& cost) {
    int n = cost.size();
    int a = 0;
    int b = 0;
    for (int i = 2; i <= n; i++) {
        int c = min(a+cost[i-2],b+cost[i-1]);
        a = b;
        b = c;
    }

    return b;
}

int main() {
    int n;
    cin >> n;
    vector<int> cost(n);
    for (int i = 0; i < n; i++) {
        cin >> cost[i];
    }

    cout << minCostClimbingStairs(cost) << endl;

    return 0;
}
```

跳台阶求方案数，用加法；最小花费求最优值，用 `min`。两道题都只依赖前两个状态，因此都可以用滚动变量将空间复杂度优化到 O(1)

## **最长公共子序列(二)**<span style="color:#e64340">   二维DP</span>

```cpp
#include <bits/stdc++.h>
using namespace std;

string LCS(string s1, string s2) {
    int m = s1.size();
    int n = s2.size();

    // dp[i][j]表示s1前i个字符和s2前j个字符的最长公共子序列长度
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    // 1. 动态规划
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {

            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            }
            else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    // 没有公共子序列
    if (dp[m][n] == 0) {
        return "-1";
    }

    // 2. 从 dp 右下角回溯，恢复公共子序列
    string ans = "";

    int i = m;
    int j = n;

    while (i > 0 && j > 0) {

        if (s1[i - 1] == s2[j - 1]) {
            ans += s1[i - 1];

            i--;
            j--;
        }
        else if (dp[i - 1][j] >= dp[i][j - 1]) {
            i--;
        }
        else {
            j--;
        }
    }

    // 回溯得到的是逆序结果
    reverse(ans.begin(), ans.end());

    return ans;
}

int main() {
    string s1, s2;

    getline(cin, s1);
    getline(cin, s2);

    cout << LCS(s1, s2) << endl;

    return 0;
}
```

### **为什么还需要回溯？**

普通 LCS 只要求长度时，可以直接返回：

```
dp[m][n]
```

但本题要返回字符串，所以必须从 DP 表的右下角倒推：

```
if (s1[i - 1] == s2[j - 1]) {
    ans += s1[i - 1];
    i--;
    j--;
}
else if (dp[i - 1][j] >= dp[i][j - 1]) {
    i--;
}
else {
    j--;
}
```

其中：

- 字符相等：记录该字符，向左上角移动。

- 字符不等：向 DP 值更大的方向移动。

- 最后通过 `reverse()` 恢复正确顺序。

如果有多个同样长的最长公共子序列，这份代码按照题中的规则，优先向上移动，返回其中一个合法答案。

**记忆**：字符相等看左上角加一，字符不等取上方和左方最大值；只求长度看右下角，要求具体序列就从右下角回溯。

## **最长公共子串**

```cpp
#include <bits/stdc++.h>
using namespace std;

string LCS(string str1, string str2) {
    int m = str1.size();
    int n = str2.size();

    int maxLen = 0;
    int endIndex = 0;

    // dp[i][j] 表示以str1[i-1]和str2[j-1]结尾的最长公共子串长度
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (str1[i - 1] == str2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
                if (dp[i][j] > maxLen) {
                    maxLen = dp[i][j];
                    endIndex = i;
                }
            }
            else {
                dp[i][j] = 0;
            }
        }
    }
    // 提取最长公共子串
    return str1.substr(endIndex - maxLen, maxLen);
}

int main() {
    string str1, str2;

    getline(cin, str1);
    getline(cin, str2);

    cout << LCS(str1, str2) << endl;

    return 0;
}
```

- 公共子序列：不连续，字符不等取 `max`。

- 公共子串：必须连续，字符不等归零。

- 公共子串恢复答案：记录最长长度和结束位置。

## **不同路径的数目(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int uniquePaths(int m, int n) {
    // dp[i][j] 表示到达 (i,j) 的路径数量
    vector<vector<int>> dp(m, vector<int>(n, 0));
    // 第一列只能一直向下走
    for (int i = 0; i < m; i++) {
        dp[i][0] = 1;
    }
    // 第一行只能一直向右走
    for (int j = 0; j < n; j++) {
        dp[0][j] = 1;
    }

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
        }
    }

    return dp[m - 1][n - 1];
}

int main() {
    int m, n;
    cin >> m >> n;

    cout << uniquePaths(m, n) << endl;

    return 0;
}
```

**第一行和第一列全为 1，其他格子等于上方加左方，答案在右下角**

优化(把二维数组压缩成一维数组)：

```cpp
#include <bits/stdc++.h>
using namespace std;

int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[j] += dp[j - 1];
        }
    }

    return dp[n - 1];
}

int main() {
    int m, n;
    cin >> m >> n;

    cout << uniquePaths(m, n) << endl;
    return 0;
}
```

## **矩阵的最小路径和**

```cpp
#include <bits/stdc++.h>
using namespace std;

int minPathSum(vector<vector<int>>& matrix) {
    int m = matrix.size();
    int n = matrix[0].size();
    // dp[i][j] 表示从左上角走到(i,j)的最小路径和
    vector<vector<int>> dp(m, vector<int>(n, 0));
    dp[0][0] = matrix[0][0];
    for (int i = 1; i < m; i++) {
        dp[i][0] = dp[i-1][0] + matrix[i][0];
    }
    for (int j = 1; j < n; j++) {
        dp[0][j] = dp[0][j-1] + matrix[0][j];
    }

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = min(dp[i-1][j], dp[i][j-1])+matrix[i][j];
        }
    }
    return dp[m-1][n-1];
}

int main() {
    int m, n;
    cin >> m >> n;

    vector<vector<int>> matrix(m, vector<int>(n));

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            cin >> matrix[i][j];
        }
    }

    cout << minPathSum(matrix) << endl;

    return 0;
}
```

由于 `dp[i][j]` 只依赖上方和左方，可以将二维 DP 压缩为一维数组

```cpp
#include <bits/stdc++.h>
using namespace std;
int minPathSum(vector<vector<int>>& matrix) {
    int m = matrix.size();
    int n = matrix[0].size();
    vector<int> dp(n, 0);
    dp[0] = matrix[0][0];

    for (int j = 1; j < n; j++) {
        dp[j] = dp[j - 1] + matrix[0][j];
    }

    for (int i = 1; i < m; i++) {
        dp[0] += matrix[i][0];

        for (int j = 1; j < n; j++) {
            dp[j] = min(dp[j], dp[j-1]) + matrix[i][j];
        }
    }

    return dp[n-1];
}

int main() {
    int m, n;
    cin >> m >> n;

    vector<vector<int>> matrix(m, vector<int>(n));

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            cin >> matrix[i][j];
        }
    }

    cout << minPathSum(matrix) << endl;

    return 0;
}
```

其中：

- 更新之前的 `dp[j]`：表示上方的最小路径和。

- 更新后的 `dp[j-1]`：表示左方的最小路径和。

**求路径数量，上方加左方；求最小路径和，上方左方取最小，再加当前格子的值。**

## **把数字翻译成字符串**

```cpp
#include <bits/stdc++.h>
using namespace std;

int solve(string nums) {
    int n = nums.size();
    // dp[i] 表示前 i 个字符的翻译方案数
    vector<int> dp(n + 1, 0);

    // 空字符串有一种空翻译方案
    dp[0] = 1;

    if (n == 0) {
        return 1;
    }

    // 第一个数字不能是 0
    dp[1] = (nums[0] != '0') ? 1 : 0;

    for (int i = 2; i <= n; i++) {

        // 1. 当前数字单独翻译
        if (nums[i - 1] != '0') {
            dp[i] = dp[i-1];
        }

        // 2. 当前数字与前一个数字组合翻译
        int num=(nums[i-2]-'0') *10+(nums[i-1]-'0');

        if (num >= 10 && num <= 26) {
            dp[i] += dp[i - 2];
        }
    }

    return dp[n];
}

int main() {
    string nums;
    cin >> nums;

    cout << solve(nums) << endl;

    return 0;
}
```

单个数字不是 0，可以继承 `dp[i-1]`；相邻两位在 10～26，可以再加 `dp[i-2]`,这道题本质上就是**带条件的斐波那契动态规划**。

## **兑换零钱(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int minMoney(vector<int>& arr, int aim) {
    const int INF = aim + 1;//无法达到的状态
    //dp[i]表示凑出金额i的最少硬币数
    vector<int> dp(aim + 1, INF);

    dp[0] = 0;
    for (int i = 1; i <= aim; i++) {
        for (int coin : arr) {
            if (i >= coin && dp[i - coin] != INF) {
                dp[i] = min(dp[i], dp[i-coin]+1);
            }
        }
    }
    return dp[aim] == INF?-1:dp[aim];
}

int main() {
    int n;
    cin >> n;
    vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }
    int aim;
    cin >> aim;
    cout << minMoney(arr, aim) << endl;

    return 0;
}
```

凑金额求最少硬币数，`dp[0]=0`，其他初始化为无穷大；每枚硬币尝试一次转移，取最小值，最终不可达返回 -1。

这道题属于**完全背包最优化问题**，因为每种硬币可以重复使用。

## **最长上升子序列(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;
int LIS(vector<int>& arr) {
    int n = arr.size();
    if (n == 0) {
        return 0;
    }
    // dp[i]表示以arr[i]结尾的最长上升子序列长度
    vector<int> dp(n, 1);

    int max_len = 1;
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (arr[i] > arr[j]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
        max_len = max(max_len, dp[i]);
    }

    return max_len;
}

int main() {
    int n;
    cin >> n;

    vector<int> arr(n);

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << LIS(arr) << endl;

    return 0;
}
```

### 优化：

面试时还可以使用 **贪心 + 二分查找** 优化。

核心维护一个数组 `tails`：

`tails[k]` 表示长度为 `k+1` 的严格上升子序列，其结尾元素可能取得的最小值。

```cpp
#include <bits/stdc++.h>
using namespace std;

int LIS(vector<int>& arr) {
    vector<int> tails;
    for (int x : arr) {
        // 找到第一个>= x的位置
        auto it = lower_bound(tails.begin(), tails.end(), x);

        if (it == tails.end()) {
            tails.push_back(x);
        } else {
            *it = x;
        }
    }

    return tails.size();
}

int main() {
    int n;
    cin >> n;

    vector<int> arr(n);

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << LIS(arr) << endl;

    return 0;
}
```

**记忆口诀：**

普通 DP：固定 `i`，枚举前面的 `j`，比当前小就尝试接上。

二分优化：维护每种长度对应的最小结尾，遇到更大的数就扩展，否则替换第一个大于等于它的位置。

## **连续子数组的最大和**

```cpp
#include <bits/stdc++.h>
using namespace std;

int FindGreatestSumOfSubArray(vector<int>& array) {
    int n = array.size();
    if (n == 0) return 0;
    int cur = array[0];
    int max_sum = array[0];
    for (int i = 1; i < n; i++) {
        cur = max(array[i], cur + array[i]);
        max_sum = max(max_sum, cur);
    }
    return max_sum;
}

int main() {
    int n;
    cin >> n;
    vector<int> array(n);
    for (int i = 0; i < n; i++) {
        cin >> array[i];
    }
    cout << FindGreatestSumOfSubArray(array) << endl;

    return 0;
}
```

**负贡献就重新开始，正贡献就继续累加；每一步更新全局最大值。**

## **最长回文子串**

```cpp
#include <bits/stdc++.h>
using namespace std;

int getLongestPalindrome(string A) {
    int n = A.size();

    if (n == 0) return 0;

    // dp[i][j] 表示 A[i...j] 是否为回文串
    vector<vector<bool>> dp(n, vector<bool>(n, false));
    int maxLen = 1;
    for (int i = n - 1; i >= 0; i--) {
        for (int j = i; j < n; j++) {
            if (A[i] == A[j] &&(j - i < 2 || dp[i + 1][j - 1])) {
                dp[i][j] = true;
                maxLen = max(maxLen, j - i + 1);
            }
        }
    }

    return maxLen;
}

int main() {
    string A;
    cin >> A;

    cout << getLongestPalindrome(A) << endl;

    return 0;
}
```

判断一个字符串是不是回文，只需要考虑：

1. 两端字符是否相等。

2. 去掉两端后，内部字符串是否也是回文。

计算 `dp[i][j]` 时，必须保证 `dp[i+1][j-1]` 已经计算完成；所以外层 `i` 要从大到小遍历，内层 `j` 从小到大遍历。

### 进阶：**中心扩展法，空间优化到 O(1)**

题目进阶要求空间复杂度为 O(1)，建议掌握下面这个版本。

每个回文串都有一个中心，可以从中心向两边扩展。

```cpp
#include <bits/stdc++.h>
using namespace std;

// 从中心向左右扩展，返回回文长度
int expand(string& s, int left, int right) {
    int n = s.size();
    while (left >= 0 && right < n &&
           s[left] == s[right]) {
        left--;
        right++;
    }
    return right - left - 1;
}

int getLongestPalindrome(string A) {
    int n = A.size();
    int ans = 0;

    for (int i = 0; i < n; i++) {
        // 奇数长度回文，例如 aba
        int len1 = expand(A, i, i);
        // 偶数长度回文，例如 abba
        int len2 = expand(A, i, i + 1);
        ans = max(ans, max(len1, len2));
    }
    return ans;
}

int main() {
    string A;
    cin >> A;

    cout << getLongestPalindrome(A) << endl;

    return 0;
}
```

**回文从中心向两边扩展，奇数一个中心，偶数两个中心。**

## **数字字符串转化成IP地址**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> res;
    void dfs(string& s, int start, int count, string path) {
        // 已经分成 4 段
        if (count == 4) {
            if (start == (int)s.size()) {
                path.pop_back();  // 去掉最后一个点
                res.push_back(path);
            }
            return;
        }

        // 每一段最多取 3 个字符
        for (int len = 1; len <= 3; len++) {
            if (start + len > (int)s.size()) {
                break;
            }

            string part = s.substr(start, len);

            // 不允许前导零
            if (part.size() > 1 && part[0] == '0') {
                break;
            }

            // 判断是否超过 255
            int num = stoi(part);

            if (num > 255) {
                break;
            }

            // 递归处理下一段
            dfs(s, start + len, count + 1, path + part + ".");
        }
    }

    vector<string> restoreIpAddresses(string s) {
        res.clear();

        // IP 地址必须由 4~12 个数字组成
        if (s.size() < 4 || s.size() > 12) {
            return res;
        }

        dfs(s, 0, 0, "");

        return res;
    }
};

int main() {
    string s;
    cin >> s;

    Solution solution;
    vector<string> ans = solution.restoreIpAddresses(s);

    // 每种合法 IP 地址输出一行
    for (const string& ip : ans) {
        cout << ip << '\n';
    }

    // 无合法结果时输出 []
    if (ans.empty()) {
        cout << "[]" << '\n';
    }

    return 0;
}
```

**每段取 1～3 位，不能有前导零，不能超过 255，分满四段且字符串恰好用完，才保存答案**

这道题的回溯不需要 `visited` 数组，因为我们是按照字符串从左到右顺序切分，而不是像全排列那样从所有元素中反复选择。

## **编辑距离(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int editDistance(string str1, string str2) {
    int m = str1.size();
    int n = str2.size();

    //dp[i][j]：str1 前i个字符转换为str2 前j个字符的最少操作次数
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    // 将 str1 前 i 个字符变成空串：删除 i 次
    for (int i = 0; i <= m; i++) {
        dp[i][0] = i;
    }

    // 将空串变成 str2 前 j 个字符：插入 j 次
    for (int j = 0; j <= n; j++) {
        dp[0][j] = j;
    }

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (str1[i - 1] == str2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            }
            else {
                dp[i][j] = min({
                    dp[i - 1][j],       // 删除
                    dp[i][j - 1],       // 插入
                    dp[i - 1][j - 1]    // 替换
                }) + 1;
            }
        }
    }

    return dp[m][n];
}

int main() {
    string str1, str2;

    getline(cin, str1);
    getline(cin, str2);

    cout << editDistance(str1, str2) << endl;

    return 0;
}
```

**相同字符不操作，不同字符三选一：删、插、替，选择操作次数最少的方案。**

## **正则表达式匹配**

```cpp
#include <bits/stdc++.h>
using namespace std;

bool match(string str, string pattern) {
    int m = str.size();
    int n = pattern.size();

    // dp[i][j]：str 前 i 个字符是否能够与 pattern 前 j 个字符完全匹配
    vector<vector<bool>> dp(m+1, vector<bool>(n+1, false));

    dp[0][0] = true;

    for (int i = 0; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (pattern[j-1] == '*') {
                if (j >= 2) {
                    // 情况1：前面的字符出现 0 次
                    dp[i][j] = dp[i][j - 2];

                    // 情况2：前面的字符出现多次
                    if (i > 0 &&
                        (pattern[j - 2] == str[i - 1] ||
                         pattern[j - 2] == '.')) {

                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                    }
                }

            } else {

                // 普通字符或 '.'
                if (i > 0&&(pattern[j-1]==str[i-1]||pattern[j-1] =='.')) {

                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
    }

    return dp[m][n];
}

int main() {
    string str, pattern;

    getline(cin, str);
    getline(cin, pattern);

    cout << (match(str, pattern) ? "true" : "false") << endl;

    return 0;
}
```

**普通字符看左上角，点号匹配任意单字符，星号要么跳过前一个字符，要么继续匹配当前字符。**

## **最长的括号子串**

```cpp
#include <bits/stdc++.h>
using namespace std;

int longestValidParentheses(string s) {
    stack<int> st;
    st.push(-1);
    int ans = 0;

    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == '(') {
            // 左括号：记录下标
            st.push(i);
        }
        else {
            // 右括号：尝试匹配左括号
            st.pop();

            if (st.empty()) {
                // 无法匹配，更新有效子串的起始边界
                st.push(i);
            }
            else {
                // 当前下标 - 栈顶下标 = 有效长度
                ans = max(ans, i - st.top());
            }
        }
    }

    return ans;
}

int main() {
    string s;
    getline(cin, s);

    cout << longestValidParentheses(s) << endl;

    return 0;
}
```

**左括号下标入栈，右括号先弹栈；栈空更新边界，不空计算长度；初始压入 -1。**

## **打家劫舍(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int rob(vector<int>& nums) {
    int n = nums.size();

    if (n == 0) return 0;
    if (n == 1) return nums[0];

    // dp[i] 表示考虑前 i+1 间房子能偷到的最大金额
    vector<int> dp(n, 0);

    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);

    for (int i = 2; i < n; i++) {
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
    }

    return dp[n - 1];
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cout << rob(nums) << endl;

    return 0;
}
```

### 优化：**空间优化到 O(1)**

因为每个状态只依赖前两个状态，可以使用滚动变量优化：

```cpp
#include <bits/stdc++.h>
using namespace std;

int rob(vector<int>& nums) {
    int prev2 = 0;
    int prev1 = 0;

    for (int x : nums) {
        int cur = max(prev1, prev2 + x);

        prev2 = prev1;
        prev1 = cur;
    }

    return prev1;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);
    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cout << rob(nums) << endl;

    return 0;
}
```

**不偷当前看前一家，偷当前加前两家，两种情况取最大。**

## **打家劫舍(二)**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // 计算 nums[left...right] 范围内的最大金额
    int solve(vector<int>& nums, int left, int right) {
        int len = right - left + 1;
        vector<int> dp(len + 1, 0);
        dp[0] = 0;
        dp[1] = nums[left];
        for (int i = 2; i <= len; i++) {
            dp[i] = max(dp[i - 1],dp[i - 2] + nums[left + i - 1]);
        }

        return dp[len];
    }

    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 0) return 0;
        if (n == 1) return nums[0];
        int case1 = solve(nums, 0, n - 2);
        int case2 = solve(nums, 1, n - 1);

        return max(case1, case2);
    }
};

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    Solution solution;

    cout << solution.rob(nums) << endl;

    return 0;
}
```

### 优化：**将空间优化到 O(1)**

使用滚动变量即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int solve(vector<int>& nums, int left, int right) {
    int prev2 = 0;
    int prev1 = 0;

    for (int i = left; i <= right; i++) {
        int cur = max(prev1, prev2 + nums[i]);

        prev2 = prev1;
        prev1 = cur;
    }

    return prev1;
}

int rob(vector<int>& nums) {
    int n = nums.size();

    if (n == 0) return 0;
    if (n == 1) return nums[0];

    return max(
        solve(nums, 0, n - 2),
        solve(nums, 1, n - 1)
    );
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cout << rob(nums) << endl;

    return 0;
}
```

环形排列，首尾不能同时偷，拆成「不偷第一间」和「不偷最后一间」，分别 DP 后取最大值

## **买卖股票的最好时机(一)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    if (n == 0) return 0;
    int min_price = prices[0];

    int max_profit = 0;

    for (int i = 1; i < n; i++) {

        // 假设今天卖出，能够获得的利润
        int profit = prices[i] - min_price;
        // 更新最大利润
        max_profit = max(max_profit, profit);
        // 更新历史最低买入价格
        min_price = min(min_price, prices[i]);
    }

    return max_profit;
}

int main() {
    int n;
    cin >> n;

    vector<int> prices(n);

    for (int i = 0; i < n; i++) {
        cin >> prices[i];
    }

    cout << maxProfit(prices) << endl;

    return 0;
}
```

**为什么先计算利润，再更新最低价格？**

这样可以明确保证买入价格来自今天之前。即使反过来写，这道题中同一天买卖产生的利润为 0，也不会影响最终答案，但先计算利润更符合“先买后卖”的题意。

**一路记录最低价，每天假设今天卖；利润大就更新，最后返回最大值。**

## **买卖股票的最好时机(二)**

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxProfit(vector<int>& prices) {
    int n = prices.size();
    int max_profit = 0;
    for (int i = 1; i < n; i++) {
        if (prices[i] > prices[i - 1]) {
            max_profit += prices[i] - prices[i - 1];
        }
    }

    return max_profit;
}

int main() {
    int n;
    cin >> n;

    vector<int> prices(n);

    for (int i = 0; i < n; i++) {
        cin >> prices[i];
    }

    cout << maxProfit(prices) << endl;

    return 0;
}
```

**允许交易多次，只要今天比昨天贵，就把上涨差价加起来。**

## **买卖股票的最好时机(三)**

```cpp
#include <bits/stdc++.h>
using namespace std;
int maxProfit(vector<int>& prices) {
    int n = prices.size();
    if (n == 0) return 0;
    // 第一次买入后的最大收益
    int buy1 = -prices[0];
    // 第一次卖出后的最大收益
    int sell1 = 0;
    // 第二次买入后的最大收益
    int buy2 = -prices[0];
    // 第二次卖出后的最大收益
    int sell2 = 0;
    for (int i = 1; i < n; i++) {
        // 1. 第一次买入
        buy1 = max(buy1, -prices[i]);
        // 2. 第一次卖出
        sell1 = max(sell1, buy1 + prices[i]);
        // 3. 第二次买入
        buy2 = max(buy2, sell1 - prices[i]);
        // 4. 第二次卖出
        sell2 = max(sell2, buy2 + prices[i]);
    }

    return sell2;
}

int main() {
    int n;
    cin >> n;

    vector<int> prices(n);

    for (int i = 0; i < n; i++) {
        cin >> prices[i];
    }

    cout << maxProfit(prices) << endl;

    return 0;
}
```

**第一次买、第一次卖、第二次买、第二次卖，四个状态顺序更新；买入减股价，卖出加股价，每一步取最大收益。**

![配图](../../../assets/interview-notes/c79ae666a37746fd.png){ loading="lazy" }
