Given a string s, of lowercase english alphabets, find the length of the longest proper prefix which is also a suffix.
Note: Prefix and suffix can be overlapping but they should not be equal to the entire string.

Examples :
```
Input: s = "abab"
Output: 2
Explanation: The string "ab" is the longest prefix and suffix.

```

```
Input: s = "aabcdaabc"
Output: 4
Explanation: The string "aabc" is the longest prefix and suffix.

```

```
Input: s = "aaaa"
Output: 3
Explanation: "aaa" is the longest prefix and suffix.

```
Constraints:
1 ≤ s.size() ≤ 106
s contains only lowercase English alphabets.

```cpp
class Solution {
  public:
    int getLPSLength(string &s) {
          int count=0;
        int prefix_ind=0;
        int suffix_ind =1;
        int pos=1;
        int len=s.length();
        while(len>suffix_ind){
            if(s[prefix_ind]==s[suffix_ind]){
                prefix_ind++;
                count++;
                  suffix_ind++;
            }else{
                prefix_ind=0;
                count=0;
                pos++;
                suffix_ind=pos;
            }
        }
        return count;
    }
};

```
