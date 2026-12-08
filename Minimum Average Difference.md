## Problem statement
- You are given a 0-indexed integer array nums of length n.
- The average difference of the index i is the absolute difference between the average of the first i + 1 elements of nums and the average of the last n - i - 1 elements. Both averages should be rounded down to the nearest integer.
- Return the index with the minimum average difference. If there are multiple such indices, return the smallest one.

### Solution:
```cpp
class Solution {
public:
    int minimumAverageDifference(vector<int>& nums) {

        int n = nums.size();
        long long avg = LONG_LONG_MAX;
        int ind;
        long long sum = accumulate(nums.begin(), nums.end(), 0LL);
        long long curr = 0;
        for (int i = 0; i < n; i++) {
            curr += nums[i];
            long long avg1 = curr / (i + 1);
            long long avg2 = 0;
            if ((sum - curr) > 0 && i != (n - 1)) {
                avg2 = (sum - curr) / (n - i - 1);
            }
            long long ab = abs(avg1 - avg2);
            if (ab < avg) {
                avg = ab;
                ind = i;
            }
        }
        return ind;
    }
};
```
- Time complexity: O(n)
- Space complexity: O(1)
