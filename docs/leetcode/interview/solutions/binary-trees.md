# 二叉树题解

[查看二叉树的解题思路与横向对比](../review.md#binary-trees) · 原笔记最后更新于 2026-11-20

## **二叉树的前序遍历**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 构建二叉树
TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));
    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 构建左子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 构建右子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 前序遍历
void dfs(TreeNode* cur, vector<int>& res) {
    if (cur == nullptr) {
        return;
    }

    res.push_back(cur->val);
    dfs(cur->left, res);
    dfs(cur->right, res);
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    vector<int> res;
    dfs(root, res);

    for (int i = 0; i < res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }
    cout << endl;

    return 0;
}
```

## **二叉树的中序遍历**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 构建二叉树
TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));
    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 构建左子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 构建右子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

void dfs(TreeNode* cur, vector<int>& res) {
    if (cur == nullptr) {
        return;
    }

    dfs(cur->left, res);
    res.push_back(cur->val);
    dfs(cur->right, res);
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    vector<int> res;
    dfs(root, res);

    for (int i = 0; i < res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }
    cout << endl;

    return 0;
}
```

## **二叉树的后序遍历**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 构建二叉树
TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));
    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 构建左子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 构建右子树
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

void dfs(TreeNode* cur, vector<int>& res) {
    if (cur == nullptr) {
        return;
    }

    dfs(cur->left, res);
    dfs(cur->right, res);
    res.push_back(cur->val);
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    vector<int> res;
    dfs(root, res);

    for (int i = 0; i < res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }
    cout << endl;

    return 0;
}
```

## **求二叉树的层序遍历**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 构建二叉树
TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 左孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 右孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 层序遍历 BFS
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> res;

    if (root == nullptr) {
        return res;
    }

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int level = q.size();
        vector<int> curr;

        for (int i = 0; i < level; i++) {
            TreeNode* node = q.front();
            q.pop();

            curr.push_back(node->val);

            if (node->left != nullptr) {
                q.push(node->left);
            }

            if (node->right != nullptr) {
                q.push(node->right);
            }
        }

        res.push_back(curr);
    }

    return res;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    vector<vector<int>> res = levelOrder(root);

    // 每一层输出一行
    for (int i = 0; i < res.size(); i++) {
        for (int j = 0; j < res[i].size(); j++) {
            if (j > 0) cout << " ";
            cout << res[i][j];
        }
        cout << endl;
    }

    return 0;
}
```

## **按之字形顺序打印二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <algorithm>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

vector<vector<int>> Print(TreeNode* pRoot) {
    vector<vector<int>> res;

    if (pRoot == nullptr) {
        return res;
    }

    queue<TreeNode*> q;
    q.push(pRoot);

    bool leftToRight = true;

    while (!q.empty()) {
        int level = q.size();
        vector<int> curr;

        for (int i = 0; i < level; i++) {
            TreeNode* node = q.front();
            q.pop();

            curr.push_back(node->val);

            if (node->left != nullptr) {
                q.push(node->left);
            }

            if (node->right != nullptr) {
                q.push(node->right);
            }
        }

        // 如果当前层需要从右向左，反转数组
        if (!leftToRight) {
            reverse(curr.begin(), curr.end());
        }

        res.push_back(curr);

        // 切换下一层的遍历方向
        leftToRight = !leftToRight;
    }

    return res;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    vector<vector<int>> res = Print(root);

    // 每一层输出一行
    for (int i = 0; i < res.size(); i++) {
        for (int j = 0; j < res[i].size(); j++) {
            if (j > 0) cout << " ";
            cout << res[i][j];
        }
        cout << endl;
    }

    return 0;
}
```

## **二叉树的最大深度**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <algorithm>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));
    queue<TreeNode*> q;
    q.push(root);
    int i = 1;
    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

int maxDepth(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }

    int left = maxDepth(root->left);
    int right = maxDepth(root->right);

    return max(left, right) + 1;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    cout << maxDepth(root) << endl;

    return 0;
}
```

## **二叉树中和为某一值的路径(一)**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 判断是否存在目标路径和
bool hasPathSum(TreeNode* root, int sum) {
    if (root == nullptr) {
        return false;
    }

    // 到达叶子节点，判断剩余目标值
    if (root->left == nullptr && root->right == nullptr) {
        return sum == root->val;
    }

    // 当前节点的值从目标和中扣除
    int remain = sum - root->val;

    return hasPathSum(root->left, remain) ||
           hasPathSum(root->right, remain);
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    int sum;
    cin >> sum;

    TreeNode* root = buildTree(nodes);

    cout << (hasPathSum(root, sum) ? "true" : "false") << endl;

    return 0;
}
```

## **二叉搜索树与双向链表**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <sstream>
#include <algorithm>
#include <cctype>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 构建二叉树
TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 左孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 右孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 记录上一个访问的节点和链表头节点
TreeNode* prevNode = nullptr;
TreeNode* headNode = nullptr;

// 中序遍历，同时修改指针
void inorder(TreeNode* root) {
    if (root == nullptr) {
        return;
    }

    // 先遍历左子树
    inorder(root->left);

    // 处理当前节点
    if (prevNode == nullptr) {
        headNode = root;
    } else {
        prevNode->right = root;
        root->left = prevNode;
    }

    prevNode = root;

    // 再遍历右子树
    inorder(root->right);
}

// 转换为双向链表
TreeNode* Convert(TreeNode* root) {
    prevNode = nullptr;
    headNode = nullptr;

    inorder(root);

    return headNode;
}

int main() {
    string input, line;

    while (getline(cin, line)) {
        input += line + " ";
    }

    // 解析输入
    vector<string> nodes;
    string token;

    for (char c : input) {
        if (c == '{' || c == '}' || c == ',' ||
            isspace(static_cast<unsigned char>(c))) {
            if (!token.empty()) {
                nodes.push_back(token);
                token.clear();
            }
        } else {
            token += c;
        }
    }

    if (!token.empty()) {
        nodes.push_back(token);
    }

    // 兼容 n + 节点序列的输入格式
    if (input.find('{') == string::npos &&
        input.find(',') == string::npos &&
        !nodes.empty()) {
        try {
            int n = stoi(nodes[0]);
            if (n == (int)nodes.size() - 1) {
                nodes.erase(nodes.begin());
            }
        } catch (...) {
        }
    }

    for (auto& s : nodes) {
        if (s == "null" || s == "NULL") {
            s = "#";
        }
    }

    TreeNode* root = buildTree(nodes);

    TreeNode* head = Convert(root);

    // 从左向右输出
    cout << "From left to right are:";

    TreeNode* tail = nullptr;

    for (TreeNode* p = head; p != nullptr; p = p->right) {
        if (p != head) cout << ",";
        cout << p->val;
        tail = p;
    }

    // 从右向左输出
    cout << ";From right to left are:";

    for (TreeNode* p = tail; p != nullptr; p = p->left) {
        if (p != tail) cout << ",";
        cout << p->val;
    }

    cout << ";" << endl;

    return 0;
}
```

## **对称的二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 判断两棵树是否互为镜像
bool isMirror(TreeNode* p, TreeNode* q) {
    // 两个节点都为空
    if (p == nullptr && q == nullptr) {
        return true;
    }

    // 只有一个节点为空
    if (p == nullptr || q == nullptr) {
        return false;
    }

    // 值相等，并且交叉比较左右子树
    return p->val == q->val
        && isMirror(p->left, q->right)
        && isMirror(p->right, q->left);
}

// 判断二叉树是否对称
bool isSymmetrical(TreeNode* root) {
    if (root == nullptr) {
        return true;
    }

    return isMirror(root->left, root->right);
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    cout << (isSymmetrical(root) ? "true" : "false") << endl;

    return 0;
}
```

## **合并二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 左孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 右孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

TreeNode* mergeTrees(TreeNode* t1, TreeNode* t2) {
    if (t1 == nullptr) {
        return t2;
    }
    if (t2 == nullptr) {
        return t1;
    }
    t1->val += t2->val;

    t1->left = mergeTrees(t1->left, t2->left);
    t1->right = mergeTrees(t1->right, t2->right);
    return t1;
}

// 层序输出合并后的二叉树
void printTree(TreeNode* root) {
    if (root == nullptr) {
        cout << "#" << endl;
        return;
    }

    queue<TreeNode*> q;
    q.push(root);

    vector<string> res;

    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();

        if (node == nullptr) {
            res.push_back("#");
        } else {
            res.push_back(to_string(node->val));

            q.push(node->left);
            q.push(node->right);
        }
    }
    while (!res.empty() && res.back() == "#") {
        res.pop_back();
    }

    for (int i = 0; i < res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }

    cout << endl;
}

int main() {
    int n1;
    cin >> n1;

    vector<string> nodes1(n1);

    for (int i = 0; i < n1; i++) {
        cin >> nodes1[i];
    }

    int n2;
    cin >> n2;

    vector<string> nodes2(n2);

    for (int i = 0; i < n2; i++) {
        cin >> nodes2[i];
    }

    TreeNode* t1 = buildTree(nodes1);
    TreeNode* t2 = buildTree(nodes2);
    TreeNode* root = mergeTrees(t1, t2);
    printTree(root);

    return 0;
}
```

## **二叉树的镜像**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <algorithm>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 左孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        // 右孩子
        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

TreeNode* Mirror(TreeNode* root) {
    if (root == nullptr) {
        return nullptr;
    }

    swap(root->left, root->right);
    Mirror(root->left);
    Mirror(root->right);
    return root;
}

void printTree(TreeNode* root) {
    if (root == nullptr) return;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        TreeNode* cur = q.front();
        q.pop();

        cout << cur->val << " ";

        if (cur->left != nullptr) {
            q.push(cur->left);
        }

        if (cur->right != nullptr) {
            q.push(cur->right);
        }
    }

    cout << endl;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    root = Mirror(root);

    printTree(root);

    return 0;
}
```

## **判断是不是二叉搜索树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

void inorder(TreeNode* root, vector<int>& res) {
    if (root == nullptr) {
        return;
    }

    inorder(root->left, res);

    res.push_back(root->val);

    inorder(root->right, res);
}

bool isValidBST(TreeNode* root) {
    vector<int> res;

    inorder(root, res);
    for (int i = 1; i < res.size(); i++) {
        if (res[i] <= res[i - 1]) {
            return false;
        }
    }
    return true;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    cout << (isValidBST(root) ? "true" : "false") << endl;

    return 0;
}
```

## **判断是不是完全二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

bool isCompleteTree(TreeNode* root) {
    if (root == nullptr) {
        return true;
    }

    queue<TreeNode*> q;
    q.push(root);

    bool flag = false;

    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();

        if (node == nullptr) {
            flag = true;
        } else {
            if (flag) {
                return false;
            }

            q.push(node->left);
            q.push(node->right);
        }
    }

    return true;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);
    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }
    TreeNode* root = buildTree(nodes);
    cout << (isCompleteTree(root) ? "true" : "false") << endl;

    return 0;
}
```

## **判断是不是平衡二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <algorithm>
#include <cmath>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < (int)nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

int getHeight(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }

    int left = getHeight(root->left);

    if (left == -1) {
        return -1;
    }

    int right = getHeight(root->right);
    if (right == -1) {
        return -1;
    }
    if (abs(left - right) > 1) {
        return -1;
    }
    return max(left, right) + 1;
}

bool IsBalanced_Solution(TreeNode* root) {
    return getHeight(root) != -1;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    TreeNode* root = buildTree(nodes);

    cout << (IsBalanced_Solution(root) ? "true" : "false") << endl;

    return 0;
}
```

## **二叉搜索树的最近公共祖先**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < (int)nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

int lowestCommonAncestor(TreeNode* root, int p, int q) {
    if (root == nullptr) {
        return -1;
    }
    if (p < root->val && q < root->val) {
        return lowestCommonAncestor(root->left, p, q);
    }
    if (p > root->val && q > root->val) {
        return lowestCommonAncestor(root->right, p, q);
    }
    return root->val;
}

int main() {
    int n;
    cin >> n;

    vector<string> nodes(n);

    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }

    int p, q;
    cin >> p >> q;

    TreeNode* root = buildTree(nodes);

    cout << lowestCommonAncestor(root, p, q) << endl;

    return 0;
}
```

### 这道题如何降空间复杂度？(字节)

从**递归**变成**迭代**即可

```cpp
int lowestCommonAncestor(TreeNode* root, int p, int q) {
    while (root != nullptr) {

        // 两个节点都在左子树
        if (p < root->val && q < root->val) {
            root = root->left;
        }

        // 两个节点都在右子树
        else if (p > root->val && q > root->val) {
            root = root->right;
        }

        // 分别在两侧，或者其中一个就是当前节点
        else {
            return root->val;
        }
    }

    return -1;
}
```

## **在二叉树中找到两个节点的最近公共祖先**

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right, *parent;

    TreeNode(int x) {
        val = x;
        left = right = parent = nullptr;
    }
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));
    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            cur->left->parent = cur;
            q.push(cur->left);
        }
        i++;

        if (i < nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            cur->right->parent = cur;
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 查找最近公共祖先
TreeNode* lowestCommonAncestor(TreeNode* root, int o1, int o2) {
    if (root == nullptr) return nullptr;

    TreeNode* node1 = nullptr;
    TreeNode* node2 = nullptr;

    // DFS 找到两个目标节点
    stack<TreeNode*> st;
    st.push(root);

    while (!st.empty() && (node1 == nullptr || node2 == nullptr)) {
        TreeNode* cur = st.top();
        st.pop();

        if (cur->val == o1) node1 = cur;
        if (cur->val == o2) node2 = cur;

        if (cur->right) st.push(cur->right);
        if (cur->left) st.push(cur->left);
    }

    if (node1 == nullptr || node2 == nullptr) {
        return nullptr;
    }

    // 记录 node1 的所有祖先
    unordered_set<TreeNode*> ancestors;

    while (node1 != nullptr) {
        ancestors.insert(node1);
        node1 = node1->parent;
    }

    // 从 node2 向上找第一个公共祖先
    while (node2 != nullptr) {
        if (ancestors.count(node2)) {
            return node2;
        }
        node2 = node2->parent;
    }

    return nullptr;
}

int main() {
    int n;
    cin >> n;

    string line;
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
    getline(cin, line);

    // 支持 {3,5,1,#} 这种输入格式
    for (char& c : line) {
        if (c == ',' || c == '{' || c == '}') {
            c = ' ';
        }
    }

    vector<string> nodes;
    string s;
    stringstream ss(line);

    while (ss >> s) {
        nodes.push_back(s);
    }

    int o1, o2;
    cin >> o1 >> o2;

    TreeNode* root = buildTree(nodes);

    TreeNode* ans = lowestCommonAncestor(root, o1, o2);

    cout << (ans ? ans->val : -1) << endl;

    return 0;
}
```

简单版：

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// 去除字符串首尾空格
string trim(string s) {
    int l = 0, r = (int)s.size() - 1;

    while (l <= r && isspace((unsigned char)s[l])) l++;
    while (l <= r && isspace((unsigned char)s[r])) r--;

    return s.substr(l, r - l + 1);
}

// 按逗号分割字符串
vector<string> split(string s) {
    vector<string> res;
    stringstream ss(s);
    string token;

    while (getline(ss, token, ',')) {
        res.push_back(trim(token));
    }

    return res;
}

// 根据层序遍历构建二叉树
TreeNode* buildTree(vector<string>& nums,
                    vector<TreeNode*>& allocated) {

    if (nums.empty() || nums[0] == "#" || nums[0] == "null")
        return nullptr;

    TreeNode* root = new TreeNode(stoi(nums[0]));
    allocated.push_back(root);

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < nums.size()) {
        TreeNode* cur = q.front();
        q.pop();

        // 构建左孩子
        if (i < nums.size() &&
            nums[i] != "#" && nums[i] != "null") {

            cur->left = new TreeNode(stoi(nums[i]));
            allocated.push_back(cur->left);
            q.push(cur->left);
        }
        i++;

        // 构建右孩子
        if (i < nums.size() &&
            nums[i] != "#" && nums[i] != "null") {

            cur->right = new TreeNode(stoi(nums[i]));
            allocated.push_back(cur->right);
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

// 普通二叉树最近公共祖先
TreeNode* dfs(TreeNode* root, int o1, int o2) {

    // 递归终止条件
    if (root == nullptr ||
        root->val == o1 ||
        root->val == o2) {
        return root;
    }

    // 分别搜索左右子树
    TreeNode* left = dfs(root->left, o1, o2);
    TreeNode* right = dfs(root->right, o1, o2);

    // 左右都找到，当前节点就是最近公共祖先
    if (left != nullptr && right != nullptr) {
        return root;
    }

    // 返回找到目标节点的那一侧
    return left != nullptr ? left : right;
}

int main() {
    string line;

    // 支持逐行读取测试用例
    while (getline(cin, line)) {

        if (line.empty()) continue;

        // 提取二叉树部分
        int l = line.find('{');
        int r = line.find('}');

        if (l == string::npos || r == string::npos)
            continue;

        string treeStr = line.substr(l + 1, r - l - 1);

        vector<string> nums = split(treeStr);

        // 提取 o1 和 o2
        string rest = line.substr(r + 1);

        for (char& c : rest) {
            if (c == ',') c = ' ';
        }

        stringstream ss(rest);

        int o1, o2;
        if (!(ss >> o1 >> o2)) continue;

        // 构建二叉树
        vector<TreeNode*> allocated;
        TreeNode* root = buildTree(nums, allocated);

        // 查找最近公共祖先
        TreeNode* ans = dfs(root, o1, o2);

        cout << (ans ? ans->val : -1) << '\n';

        // 释放节点内存
        for (TreeNode* node : allocated) {
            delete node;
        }
    }

    return 0;
}
```

## **序列化二叉树**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <string>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(vector<string>& nodes) {
    if (nodes.empty() || nodes[0] == "#") {
        return nullptr;
    }

    TreeNode* root = new TreeNode(stoi(nodes[0]));

    queue<TreeNode*> q;
    q.push(root);

    int i = 1;

    while (!q.empty() && i < (int)nodes.size()) {
        TreeNode* cur = q.front();
        q.pop();

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->left = new TreeNode(stoi(nodes[i]));
            q.push(cur->left);
        }
        i++;

        if (i < (int)nodes.size() && nodes[i] != "#") {
            cur->right = new TreeNode(stoi(nodes[i]));
            q.push(cur->right);
        }
        i++;
    }

    return root;
}

void serialize(TreeNode* root, string& s) {
    if (root == nullptr) {
        s += "#,";
        return;
    }

    s += to_string(root->val) + ",";
    serialize(root->left, s);
    serialize(root->right, s);
}

TreeNode* deserialize(const string& s, int& index) {
    if (index >= (int)s.size()) {
        return nullptr;
    }

    // 找到当前字段的结束位置
    int end = s.find(',', index);

    if (end == (int)string::npos) {
        return nullptr;
    }

    string token = s.substr(index, end - index);
    index = end + 1;

    // 空节点
    if (token == "#") {
        return nullptr;
    }

    // 创建当前节点（支持负数）
    int val = stoi(token);
    TreeNode* root = new TreeNode(val);

    // 递归构建左右子树
    root->left = deserialize(s, index);
    root->right = deserialize(s, index);

    return root;
}

void printTree(TreeNode* root) {
    if (root == nullptr) {
        cout << "#" << endl;
        return;
    }

    queue<TreeNode*> q;
    q.push(root);

    vector<string> res;

    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();

        if (node == nullptr) {
            res.push_back("#");
        } else {
            res.push_back(to_string(node->val));

            q.push(node->left);
            q.push(node->right);
        }
    }

    while (!res.empty() && res.back() == "#") {
        res.pop_back();
    }

    for (int i = 0; i < (int)res.size(); i++) {
        if (i > 0) cout << " ";
        cout << res[i];
    }
    cout << endl;
}

int main() {
    int n;
    cin >> n;
    vector<string> nodes(n);
    for (int i = 0; i < n; i++) {
        cin >> nodes[i];
    }
    // 构建原始二叉树
    TreeNode* root = buildTree(nodes);
    // 序列化
    string s;
    serialize(root, s);
    cout << s << endl;
    // 反序列化
    int index = 0;
    TreeNode* newRoot = deserialize(s, index);
    // 验证重建结果
    printTree(newRoot);
    return 0;
}
```

序列化：根左右，空节点写 #。

反序列化：读一个值，创建一个节点，递归恢复左子树，再恢复右子树。

## **重建二叉树**

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

vector<int> preorder, inorder;
unordered_map<int, int> pos;

TreeNode* build(int preL, int preR, int inL, int inR) {
    if (preL > preR || inL > inR) {
        return nullptr;
    }

    // 前序遍历第一个元素就是根节点
    int rootVal = preorder[preL];
    TreeNode* root = new TreeNode(rootVal);

    // 找到根节点在中序遍历中的位置
    int k = pos[rootVal];

    // 左子树节点数量
    int leftSize = k - inL;

    // 递归构建左子树
    root->left = build(preL + 1,preL + leftSize,inL,k - 1);

    // 递归构建右子树
    root->right = build(preL + leftSize + 1,preR,k + 1,inR);

    return root;
}

void printTree(TreeNode* root) {
    if (root == nullptr) {
        cout << "#" << endl;
        return;
    }

    queue<TreeNode*> q;
    q.push(root);

    vector<string> ans;

    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();

        if (node == nullptr) {
            ans.push_back("#");
        } else {
            ans.push_back(to_string(node->val));

            q.push(node->left);
            q.push(node->right);
        }
    }

    while (!ans.empty() && ans.back() == "#") {
        ans.pop_back();
    }

    for (int i = 0; i < (int)ans.size(); i++) {
        if (i) cout << " ";
        cout << ans[i];
    }

    cout << endl;
}

int main() {
    int n;
    cin >> n;

    preorder.resize(n);
    inorder.resize(n);

    for (int i = 0; i < n; i++) {
        cin >> preorder[i];
    }

    for (int i = 0; i < n; i++) {
        cin >> inorder[i];
        pos[inorder[i]] = i;
    }

    TreeNode* root = nullptr;

    if (n > 0) {
        root = build(0, n - 1, 0, n - 1);
    }

    printTree(root);

    return 0;
}
```

## **输出二叉树的右视图**

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

vector<int> preOrder, inOrder;
unordered_map<int, int> pos;

TreeNode* build(int preL, int preR, int inL, int inR) {
    if (preL > preR) {
        return nullptr;
    }

    int rootVal = preOrder[preL];
    TreeNode* root = new TreeNode(rootVal);

    int k = pos[rootVal];
    int leftSize = k - inL;

    root->left = build(preL + 1,preL + leftSize,inL,k - 1);
    root->right = build(preL + leftSize + 1,preR,k + 1,inR);
    return root;
}

vector<int> rightView(TreeNode* root) {
    vector<int> res;
    if (root == nullptr) {
        return res;
    }
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();

        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();

            if (i == size - 1) {
                res.push_back(node->val);
            }
            if (node->left != nullptr) {
                q.push(node->left);
            }
            if (node->right != nullptr) {
                q.push(node->right);
            }
        }
    }

    return res;
}

int main() {
    int n;
    cin >> n;

    preOrder.resize(n);
    inOrder.resize(n);

    // 输入前序遍历
    for (int i = 0; i < n; i++) {
        cin >> preOrder[i];
    }

    // 输入中序遍历，并记录节点位置
    for (int i = 0; i < n; i++) {
        cin >> inOrder[i];
        pos[inOrder[i]] = i;
    }

    // 重建二叉树
    TreeNode* root = nullptr;

    if (n > 0) {
        root = build(0, n - 1, 0, n - 1);
    }

    // 求右视图
    vector<int> ans = rightView(root);

    // 输出
    for (int i = 0; i < (int)ans.size(); i++) {
        if (i > 0) cout << " ";
        cout << ans[i];
    }

    cout << endl;

    return 0;
}
```

dfs写法：

```cpp
class Solution {
private:
    vector<int> res;
    void dfs(TreeNode* node,int depth){
        if(!node) return;
        if(depth == res.size()) res.push_back(node->val);
        dfs(node->right,depth+1);
        dfs(node->left,depth+1);
    }
public:
    vector<int> rightSideView(TreeNode* root) {
        dfs(root,0);
        return res;
    }
};
```
