# 字符串题解

[查看字符串的解题思路与横向对比](../review.md#strings) · 原笔记最后更新于 2026-11-20

## **字符串变形**

```cpp
#include <bits/stdc++.h>
using namespace std;

string trans(string s, int n) {

    // 1. 转换大小写
    for (int i = 0; i < n; i++) {
        if (s[i] >= 'a' && s[i] <= 'z') {
            s[i] = s[i] - 'a' + 'A';
        }
        else if (s[i] >= 'A' && s[i] <= 'Z') {
            s[i] = s[i] - 'A' + 'a';
        }
    }

    // 2. 反转整个字符串
    reverse(s.begin(), s.end());

    // 3. 反转每个单词
    int left = 0;

    for (int right = 0; right <= n; right++) {

        // 遇到空格或字符串末尾
        if (right == n || s[right] == ' ') {

            reverse(s.begin()+left,s.begin()+right);
            left = right + 1;
        }
    }

    return s;
}

int main() {
    string s;
    int n;

    // getline 可以读取包含空格的字符串
    getline(cin, s);
    cin >> n;

    cout << trans(s, n) << endl;

    return 0;
}
```

**先大小写互换，再整体反转，最后逐个单词反转。**

## **最长公共前缀**

```cpp
#include <bits/stdc++.h>
using namespace std;

string longestCommonPrefix(vector<string>& strs) {
    if (strs.empty()) return "";
    const string& first = strs[0];
    for (int i = 0; i < (int)first.size(); i++) {
        char c = first[i];
        for (int j = 1; j < (int)strs.size(); j++) {
            if (i >= (int)strs[j].size()||strs[j][i] != c) {
                return first.substr(0, i);
            }
        }
    }
    return first;
}

int main() {
    int n;
    cin >> n;
    // 清除输入 n 后残留的换行符
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
    vector<string> strs(n);
    for (int i = 0; i < n; i++) {
        getline(cin, strs[i]);
    }
    cout << longestCommonPrefix(strs) << '\n';

    return 0;
}
```

**以第一个字符串为基准，逐位比较所有字符串，遇到不同或越界，直接截取前缀返回。**

## **验证IP地址**

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string solve(string IP) {

        // 1. 判断 IPv4
        if (IP.find('.') != string::npos) {
            int n = IP.size();
            int count = 0;
            int start = 0;

            for (int i = 0; i <= n; i++) {
                if (i == n || IP[i] == '.') {

                    string part = IP.substr(start, i - start);

                    // 每段必须有 1~3 个字符
                    if (part.empty() || part.size() > 3)
                        return "Neither";

                    // 不允许前导零
                    if (part.size() > 1 && part[0] == '0')
                        return "Neither";

                    int num = 0;

                    // 检查是否全部为数字
                    for (char c : part) {
                        if (c < '0' || c > '9')
                            return "Neither";

                        num = num * 10 + (c - '0');
                    }

                    // 数字不能超过 255
                    if (num > 255)
                        return "Neither";

                    count++;
                    start = i + 1;
                }
            }

            return count == 4 ? "IPv4" : "Neither";
        }

        // 2. 判断 IPv6
        if (IP.find(':') != string::npos) {
            int n = IP.size();
            int count = 0;
            int start = 0;

            for (int i = 0; i <= n; i++) {
                if (i == n || IP[i] == ':') {

                    string part = IP.substr(start, i - start);

                    // 每段必须有 1~4 个字符
                    if (part.empty() || part.size() > 4)
                        return "Neither";

                    // 检查十六进制字符是否合法
                    for (char c : part) {
                        bool valid =
                            (c >= '0' && c <= '9') ||
                            (c >= 'a' && c <= 'f') ||
                            (c >= 'A' && c <= 'F');

                        if (!valid)
                            return "Neither";
                    }

                    count++;
                    start = i + 1;
                }
            }

            return count == 8 ? "IPv6" : "Neither";
        }

        return "Neither";
    }
};

int main() {
    string IP;
    cin >> IP;

    Solution solution;
    cout << solution.solve(IP) << '\n';

    return 0;
}
```

**IPv4 四段十进制，范围 0～255，无前导零；IPv6 八段十六进制，每段长度 1～4，字符只能是 0～9、a～f、A～F。**

## **大数加法**

```cpp
#include <bits/stdc++.h>
using namespace std;

string solve(string s, string t) {
    int i = (int)s.length() - 1;
    int j = (int)t.length() - 1;
    int add = 0; 

    string ans = "";

    while (i >= 0 || j >= 0 || add != 0) {
        int x = i >= 0 ? s[i] - '0' : 0;
        int y = j >= 0 ? t[j] - '0' : 0;
        int result = x + y + add;
        ans.push_back('0' + result % 10);
        add = result / 10;
        i--;
        j--;
    }
    reverse(ans.begin(), ans.end());

    return ans;
}

int main() {
    string s, t;
    // getline 支持读取空字符串
    getline(cin, s);
    getline(cin, t);

    cout << solve(s, t) << endl;

    return 0;
}
```

**双指针从末尾开始，逐位加上进位，个位存结果，十位当进位，最后反转字符串。**
