## Problem statement
- You are given a 0-indexed array nums that consists of n distinct positive integers. Apply m operations to this array, where in the ith operation you replace the number operations[i][0] with operations[i][1].
- It is guaranteed that in the ith operation:
  - operations[i][0] exists in nums.
  - operations[i][1] does not exist in nums.
- Return the array obtained after applying all the operations.

### Solution:
```cpp
class Solution {
public:
    vector<int> arrayChange(vector<int>& nums,
                            vector<vector<int>>& operations) {

        unordered_map<int, int> mp;
        for (int i = 0; i < nums.size(); i++) {
            mp[nums[i]] = i;
        }
        vector<int> res(nums.begin(), nums.end());
        int m = operations.size();
        for (int i = 0; i < m; i++) {
            int u = operations[i][0];
            int v = operations[i][1];
            int ind = mp[u];
            mp.erase(u);
            mp[v] = ind;
            res[ind] = v;
        }
        return res;
    }
};
```
- Time complexity: O(n+m)
- Space complexity: O(n)
