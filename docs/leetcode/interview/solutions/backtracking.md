# 递归与回溯题解

[查看递归与回溯的解题思路与横向对比](../review.md#backtracking) · 原笔记最后更新于 2026-11-20

## **没有重复项数字的全排列**

```cpp
#include <bits/stdc++.h>
using namespace std;

// 回溯函数
void backtrack(vector<int>& nums,vector<int>& path,
               vector<bool>& visited,vector<vector<int>>& res) {
    // 1. 递归终止条件
    if (path.size() == nums.size()) {
        res.push_back(path);
        return;
    }
    // 2. 枚举当前可以选择的数字
    for (int i = 0; i < nums.size(); i++) {

        // 已使用的数字不能重复选择
        if (visited[i]) {
            continue;
        }

        // 3. 做选择
        visited[i] = true;
        path.push_back(nums[i]);

        // 4. 进入下一层递归
        backtrack(nums, path, visited, res);

        // 5. 撤销选择（回溯）
        path.pop_back();
        visited[i] = false;
    }
}

vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> res;
    vector<int> path;
    vector<bool> visited(nums.size(), false);

    // 为了保证字典序输出
    sort(nums.begin(), nums.end());

    backtrack(nums, path, visited, res);

    return res;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    vector<vector<int>> ans = permute(nums);

    // 每一种排列输出一行
    for (auto& v : ans) {
        for (int i = 0; i < v.size(); i++) {
            if (i > 0) cout << " ";
            cout << v[i];
        }
        cout << endl;
    }

    return 0;
}
```

**做选择 → 标记已访问 → 递归下一层 → 撤销选择 → 恢复访问状态**

## **有重复项数字的全排列**

```cpp
#include <bits/stdc++.h>
using namespace std;

void backtrack(vector<int>& nums,
               vector<int>& path,
               vector<bool>& visited,
               vector<vector<int>>& res) {

    if (path.size() == nums.size()) {
        res.push_back(path);
        return;
    }
    for (int i = 0; i < (int)nums.size(); i++) {
        if (visited[i]) {
            continue;
        }
        
        if (i > 0 && nums[i] == nums[i - 1]&& !visited[i - 1]) {
            continue;// 同一层去重
        }

        visited[i] = true;
        path.push_back(nums[i]);
        backtrack(nums, path, visited, res);
        path.pop_back();
        visited[i] = false;
    }
}

vector<vector<int>> permuteUnique(vector<int>& nums) {
    vector<vector<int>> res;
    vector<int> path;
    vector<bool> visited(nums.size(), false);

    // 排序，使相同元素相邻
    sort(nums.begin(), nums.end());

    backtrack(nums, path, visited, res);

    return res;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    vector<vector<int>> ans = permuteUnique(nums);

    // 每种排列输出一行
    for (auto& v : ans) {
        for (int i = 0; i < (int)v.size(); i++) {
            if (i > 0) cout << " ";
            cout << v[i];
        }
        cout << endl;
    }

    return 0;
}
```

在上一道题上加剪枝、排序

## **岛屿数量**

```cpp
#include <bits/stdc++.h>
using namespace std;

int m, n;

// DFS：将相连的陆地全部标记为已访问
void dfs(vector<vector<char>>& grid, int i, int j) {
    // 越界或者不是未访问的陆地
    if (i < 0 || i >= m || j < 0 || j >= n ||
        grid[i][j] != '1') {
        return;
    }

    // 标记当前陆地已访问
    grid[i][j] = '2';

    // 向四个方向搜索
    dfs(grid, i - 1, j);  // 上
    dfs(grid, i + 1, j);  // 下
    dfs(grid, i, j - 1);  // 左
    dfs(grid, i, j + 1);  // 右
}

// 计算岛屿数量
int solve(vector<vector<char>>& grid) {
    if (grid.empty() || grid[0].empty()) {
        return 0;
    }

    m = grid.size();
    n = grid[0].size();

    int ans = 0;

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {

            // 发现一块新岛屿
            if (grid[i][j] == '1') {
                ans++;

                // 标记整个岛屿
                dfs(grid, i, j);
            }
        }
    }

    return ans;
}

int main() {
    cin >> m >> n;

    vector<vector<char>> grid(m, vector<char>(n));

    // 输入矩阵
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            cin >> grid[i][j];
        }
    }

    cout << solve(grid) << endl;

    return 0;
}
```

**遍历矩阵，遇到 1 就加一，DFS 四方向扩散，将整个岛屿标记为已访问**

## **字符串的排列**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    void backtrack(string& str,string& path,
                   vector<bool>& visited,vector<string>& res) {
        if (path.size() == str.size()) {
            res.push_back(path);
            return;
        }
        for (int i = 0; i < (int)str.size(); i++) {
            if (visited[i]) {
                continue;
            }
            // 同一层去重
            if (i > 0 &&str[i] == str[i - 1] &&!visited[i - 1]) {
                continue;
            }

            visited[i] = true;
            path.push_back(str[i]);
            backtrack(str, path, visited, res);
            path.pop_back();
            visited[i] = false;
        }
    }

public:
    vector<string> Permutation(string str) {
        vector<string> res;
        string path;

        if (str.empty()) {
            return res;
        }

        // 排序，方便去重并保证字典序
        sort(str.begin(), str.end());
        vector<bool> visited(str.size(), false);
        backtrack(str, path, visited, res);
        return res;
    }
};

int main() {
    string str;
    cin >> str;
    Solution solution;
    vector<string> ans = solution.Permutation(str);
    for (const string& s : ans) {
        cout << s << '\n';
    }

    return 0;
}
```

**先排序，选字符，标记访问，递归，撤销选择；同层重复字符要跳过**

## **N皇后问题**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int ans = 0;
    void dfs(int row, int n, vector<int>& pos) {
        // 所有行都成功放置皇后
        if (row == n) {
            ans++;
            return;
        }
        // 尝试当前行的每一列
        for (int col = 0; col < n; col++) {
            bool valid = true;

            // 检查之前放置的皇后
            for (int i = 0; i < row; i++) {

                // 同一列冲突
                if (pos[i] == col) {
                    valid = false;
                    break;
                }

                // 同一对角线冲突
                if (abs(row - i) == abs(col - pos[i])) {
                    valid = false;
                    break;
                }
            }

            if (!valid) {
                continue;
            }

            // 当前行放置皇后
            pos[row] = col;

            // 递归处理下一行
            dfs(row + 1, n, pos);

            // 撤销选择（回溯）
            pos[row] = -1;
        }
    }

public:
    int Nqueen(int n) {
        ans = 0;

        vector<int> pos(n, -1);

        dfs(0, n, pos);

        return ans;
    }
};

int main() {
    int n;
    cin >> n;

    Solution solution;

    cout << solution.Nqueen(n) << endl;

    return 0;
}
```

**一行一个皇后，逐列尝试；同列不能放，对角线不能放；合法则递归，返回后回溯**

## **括号生成**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    void dfs(int n, int left, int right,
             string& path, vector<string>& res) {

        // 已经使用 n 个左括号和 n 个右括号
        if (left == n && right == n) {
            res.push_back(path);
            return;
        }

        // 1. 左括号没有用完，可以继续添加
        if (left < n) {
            path.push_back('(');

            dfs(n, left + 1, right, path, res);

            // 回溯
            path.pop_back();
        }

        // 2. 右括号数量必须小于左括号
        if (right < left) {
            path.push_back(')');

            dfs(n, left, right + 1, path, res);

            // 回溯
            path.pop_back();
        }
    }

public:
    vector<string> generateParenthesis(int n) {
        vector<string> res;
        string path;

        dfs(n, 0, 0, path, res);

        return res;
    }
};

int main() {
    int n;
    cin >> n;

    Solution solution;

    vector<string> ans = solution.generateParenthesis(n);

    // 每种合法括号组合输出一行
    for (const string& s : ans) {
        cout << s << endl;
    }

    return 0;
}
```

- 左括号没用完就能放。

- 右括号必须比左括号少才能放。

- 左右括号都用完就保存答案。

- 每次递归完成后必须撤销选择。

## **矩阵最长递增路径**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int m, n;
    vector<vector<int>> memo;

    // 上、下、左、右
    int dx[4] = {-1, 1, 0, 0};
    int dy[4] = {0, 0, -1, 1};

    int dfs(vector<vector<int>>& matrix, int i, int j) {
        // 已经计算过，直接返回
        if (memo[i][j] != 0) {
            return memo[i][j];
        }

        // 当前节点本身就是长度为 1 的路径
        int best = 1;

        // 遍历上下左右四个方向
        for (int k = 0; k < 4; k++) {
            int x = i + dx[k];
            int y = j + dy[k];

            // 判断是否越界
            if (x < 0 || x >= m || y < 0 || y >= n) {
                continue;
            }

            // 只能向更大的数字移动
            if (matrix[x][y] > matrix[i][j]) {
                best = max(best, 1 + dfs(matrix, x, y));
            }
        }

        // 记忆化保存结果
        memo[i][j] = best;

        return best;
    }

public:
    int solve(vector<vector<int>>& matrix) {
        if (matrix.empty() || matrix[0].empty()) {
            return 0;
        }

        m = matrix.size();
        n = matrix[0].size();

        // 初始化记忆化数组
        memo.assign(m, vector<int>(n, 0));

        int ans = 0;

        // 从每一个位置出发进行 DFS
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                ans = max(ans, dfs(matrix, i, j));
            }
        }

        return ans;
    }
};

int main() {
    int m, n;
    cin >> m >> n;

    vector<vector<int>> matrix(m, vector<int>(n));

    // 输入矩阵
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            cin >> matrix[i][j];
        }
    }

    Solution solution;

    cout << solution.solve(matrix) << endl;

    return 0;
}
```

**从每个格子出发，只走更大的数；DFS 求最长，memo 存结果，最后取全局最大值**
