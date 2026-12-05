## Problem statement
- You are given a string s consisting of lowercase English letters.
- You must repeatedly perform the following operation while the string s has at least two consecutive characters:
- Remove the leftmost pair of adjacent characters in the string that are consecutive in the alphabet, in either order (e.g., 'a' and 'b', or 'b' and 'a').
  - Shift the remaining characters to the left to fill the gap.
  - Return the resulting string after no more operations can be performed.

- Note: Consider the alphabet as circular, thus 'a' and 'z' are consecutive.

### Logic:
- stack

### Solution:
```cpp
class Solution {
public:
    string resultingString(string s) {

        stack<char> st;
        for (auto it : s) {

            if (st.empty()) {
                st.push(it);
            } else {
                char ch = st.top();
                if ((ch == 'z' && it == 'a') || (ch == 'a' && it == 'z')) {
                    st.pop();
                    continue;
                }
                int diff = abs((ch - 'a') - (it - 'a'));
                if (diff == 1) {
                    st.pop();
                } else {
                    st.push(it);
                }
            }
        }
        string str = "";
        while (!st.empty()) {
            str += st.top();
            st.pop();
        }
        if (str.length() == 0) {
            return str;
        }
        reverse(str.begin(), str.end());
        return str;
    }
};
```
- Time complexity: O(n)
- Space complexity: O(n)
