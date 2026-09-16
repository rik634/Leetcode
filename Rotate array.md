## Problem statement
- Given an integer array nums, rotate the array to the right by k steps, where k is non-negative.



### Basic
```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        
        int n = nums.size();
        for(int i=0;i<k;i++)
        {
            int temp = nums[n-1];
            for(int i=n-1;i>0;i--){
                nums[i]=nums[i-1];
            }
            nums[0]=temp;
        }
    }
};
```
- Time complexity: O(n*k)
- Space complexity: O(1)
  
### Brute force  (direct placement)
```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        
        int n = nums.size();
        vector<int> res(n,0);
       for(int i=0;i<n;i++)
       {
        res[(i+k)%n]=nums[i];
       }
       nums=res;
    }
};
```
- Time complexity: O(n)
- Space complexity: O(n)

### Better
```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {

        int n = nums.size();
        if(n==1){
            return;
        }
        k=k%n;
        reverse(nums.begin(), nums.begin() + n - k);
        reverse(nums.begin() + n - k, nums.end());
        reverse(nums.begin(), nums.end());
    }
};
```
- Time complexity: O(n)
- Space complexity: O(1)

### Optimal
```cpp
class Solution {
public:
    void reverseA(vector<int>& nums, int l, int r) {
        while (l < r) {
            swap(nums[l], nums[r]);
            l++;
            r--;
        }
    }
    void rotate(vector<int>& nums, int k) {

        int n = nums.size();
        reverseA(nums, 0, n - 1);
        reverseA(nums, 0, k - 1);
        reverseA(nums, k, n - 1);
    }
};
```
- Time complexity: O(N)
- Space complexity: O(1)

## Interview Tips
- Present the direct placement approach first since it is the most intuitive O(n) time, O(n) space solution, then offer the three reversal trick as the in place follow up.

- If the interviewer says "can you do this without extra space", think: the three reversal trick, reverse the whole array, then each of the two segments.
- If the interviewer says "what if k is much larger than n", think: reduce k modulo n first, since a full rotation changes nothing.
- If the interviewer says "why do three reversals equal one rotation", think: the first reversal flips everything, and the next two reversals correct each segment's internal order back to normal.

