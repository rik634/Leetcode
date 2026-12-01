## Problem statement
- An ugly number is a positive integer that is divisible by a, b, or c.
- Given four integers n, a, b, and c, return the nth ugly number.

### Logic:
- binary search + inclusion-exclusion principle
  
### solution:
```cpp
class Solution {
public:
    long long findCount(long long a, long long b, long long c, long long num) {

        return (num / a) + (num / b) + (num / c) - (num / lcm(a, b)) -
               (num / lcm(b, c)) - (num / lcm(a, c)) +
               (num / lcm(a, lcm(b, c)));
    }
    int nthUglyNumber(int n, int a, int b, int c) {

        long long l = 1;
        long long r = 2e9;

        while (l <= r) {
            long long mid = l + (r - l) / 2;
            long long count = findCount(a, b, c, mid);
            if (count < n) {
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }
        return (int)l;
    }
};
```
- Time complexity: O((log M) * (log min(a,b,c)))   (M = 1 to 2e9 range, each lcm takes euclidean time complexity, so minimmum is min(a,c,b) )
- space complexity: O(1)
