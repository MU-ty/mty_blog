# 模拟题解

[查看模拟的解题思路与横向对比](../review.md#simulation) · 原笔记最后更新于 2026-11-20

## **旋转数组**

```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> solve(int n, int m, vector<int>& a) {
    m = m % n;
    reverse(a.begin(), a.end());
    reverse(a.begin(), a.begin() + m);
    reverse(a.begin() + m, a.end());
    return a;
}

int main() {
    int n, m;
    cin >> n >> m;
    vector<int> a(n);
    for (int i = 0; i < n; i++) {
        cin >> a[i];
    }
    vector<int> res = solve(n, m, a);
    for (int i = 0; i < n; i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }
    cout << endl;
    return 0;
}
```

**右旋 m 位，先整体反转，再反转前 m 个，最后反转后 n-m 个。**

## **螺旋矩阵**

```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    vector<int> ans;

    if (matrix.empty() || matrix[0].empty()) {
        return ans;
    }

    int dx[4] = {0, 1, 0, -1};
    int dy[4] = {1, 0, -1, 0};

    int m = matrix.size();
    int n = matrix[0].size();

    int total = m * n;

    int x = 0, y = -1;
    for (int dir = 0; ans.size() < total;
         dir = (dir + 1) % 4) {
        for (int k = 0; k < n; k++) {
            x += dx[dir];
            y += dy[dir];

            ans.push_back(matrix[x][y]);
        }
        m--;
        swap(m, n);
    }

    return ans;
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

    vector<int> ans = spiralOrder(matrix);

    for (int i = 0; i < (int)ans.size(); i++) {
        if (i > 0) cout << " ";
        cout << ans[i];
    }

    cout << endl;

    return 0;
}
```

**右下左上循环走，每走一边长度减一，交换行列继续走，直到遍历完所有元素。**

## **顺时针旋转矩阵**

```cpp
#include <bits/stdc++.h>
using namespace std;
vector<vector<int>> rotateMatrix(vector<vector<int>>& mat, int n) {
    //沿主对角线转置矩阵
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < i; j++) {
            swap(mat[i][j], mat[j][i]);
        }
    }

    //将每一行反转
    for (int i = 0; i < n; i++) {
        reverse(mat[i].begin(), mat[i].end());
    }

    return mat;
}

int main() {
    int n;
    cin >> n;

    vector<vector<int>> mat(n, vector<int>(n));

    // 输入矩阵
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cin >> mat[i][j];
        }
    }

    // 直接原地旋转
    rotateMatrix(mat, n);

    // 输出旋转后的矩阵
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (j > 0) cout << " ";
            cout << mat[i][j];
        }
        cout << '\n';
    }

    return 0;
}
```

**顺时针旋转九十度，先转置，再反转每一行。**

![配图](../../../assets/interview-notes/d5ca7f2360d3f526.png){ loading="lazy" }
