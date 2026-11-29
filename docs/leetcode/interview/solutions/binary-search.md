# 二分查找题解

[查看二分查找的解题思路与横向对比](../review.md#binary-search) · 原笔记最后更新于 2026-11-20

## 二分查找-Ⅰ

```cpp
#include <iostream>
#include <vector>
using namespace std;

int binarySearch(vector<int>& nums, int target) {
    int left = 0;
    int right = nums.size() - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else {
            left = mid + 1;
        }
    }

    return -1;
}

int main() {
    int n, target;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cin >> target;

    cout << binarySearch(nums, target) << endl;

    return 0;
}
```

## 二维数组中的查找

```cpp
#include <iostream>
#include <vector>
using namespace std;

bool Find(int target, vector<vector<int>>& array) {
    if (array.empty() || array[0].empty()) {
        return false;
    }
    int rows = array.size();
    int cols = array[0].size();
    int i = 0;
    int j = cols - 1;

    while (i < rows && j >= 0) {
        if (array[i][j] == target) {
            return true;
        } else if (array[i][j] > target) {
            j--;
        } else {
            i++;
        }
    }

    return false;
}

int main() {
    int n, m, target;
    cin >> n >> m;
    vector<vector<int>> array(n, vector<int>(m));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            cin >> array[i][j];
        }
    }
    cin >> target;
    cout << (Find(target, array) ? "true" : "false") << endl;
    return 0;
}
```

## 寻找峰值

```cpp
#include <iostream>
#include <vector>
using namespace std;

int findPeakElement(vector<int>& nums) {
    int left = 0;
    int right = nums.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] < nums[mid + 1]) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cout << findPeakElement(nums) << endl;

    return 0;
}
```

## 数组中的逆序对

```cpp
#include <iostream>
#include <vector>
using namespace std;
const int MOD = 1000000007;
long long mergeSort(vector<int>& nums, vector<int>& temp,int left, int right) {
    if (left >= right) {
        return 0;
    }
    int mid = left + (right - left) / 2;
    long long count = mergeSort(nums, temp, left, mid);
    count += mergeSort(nums, temp, mid + 1, right);
    
    // 合并两个有序数组
    int i = left;
    int j = mid + 1;
    int k = left;

    while (i <= mid && j <= right) {
        if (nums[i] <= nums[j]) {
            temp[k++] = nums[i++];
        } else {
            temp[k++] = nums[j++];
            count += mid - i + 1;
        }
    }

    // 左边剩余元素
    while (i <= mid) {
        temp[k++] = nums[i++];
    }

    // 右边剩余元素
    while (j <= right) {
        temp[k++] = nums[j++];
    }

    // 拷贝回原数组
    for (int p = left; p <= right; p++) {
        nums[p] = temp[p];
    }

    return count % MOD;
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);
    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    if (n == 0) {
        cout << 0 << endl;
        return 0;
    }

    vector<int> temp(n);

    cout << mergeSort(nums, temp, 0, n - 1) << endl;

    return 0;
}
```

## 旋转数组的最小数字

```cpp
#include <iostream>
#include <vector>
using namespace std;

int minNumberInRotateArray(vector<int>& nums) {
    int left = 0;
    int right = nums.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right]) {
            left = mid + 1;
        } else if (nums[mid] == nums[right]) {
            right--;
        } else {
            right = mid;
        }
    }

    return nums[left];
}

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);

    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    cout << minNumberInRotateArray(nums) << endl;

    return 0;
}
```

## 比较版本号

```cpp
#include <iostream>
#include <string>
using namespace std;

int compare(string version1, string version2) {
    int i = 0, j = 0;
    int n = version1.size();
    int m = version2.size();

    while (i < n || j < m) {
        long long num1 = 0;
        long long num2 = 0;

        while (i < n && version1[i] != '.') {
            num1 = num1 * 10 + (version1[i] - '0');
            i++;
        }

        while (j < m && version2[j] != '.') {
            num2 = num2 * 10 + (version2[j] - '0');
            j++;
        }

        if (num1 > num2) {
            return 1;
        }

        if (num1 < num2) {
            return -1;
        }

        if (i < n) {
            i++;
        }

        if (j < m) {
            j++;
        }
    }

    return 0;
}

int main() {
    string version1, version2;

    cin >> version1 >> version2;

    cout << compare(version1, version2) << endl;

    return 0;
}
```
