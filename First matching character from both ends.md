## Problem statement
- You are given a string s of length n consisting of lowercase English letters.
- Return the smallest index i such that s[i] == s[n - i - 1].
- If no such index exists, return -1.

### Solution:
```cpp
class Solution {
public:
    int firstMatchingIndex(string s) {
        
        int n = s.length();
        int l=0;
        int r = n-1;
        while(l<=r){
            if(s[l]==s[r]){
                return l;
            }
            l++;
            r--;
        }
        return -1;
    }
};
```
- Time complexity: O(n)
- Space complexity: O(1)
