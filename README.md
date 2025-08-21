# Mastering String Problems in DSA

Strings are one of the **most common data structures** in interviews. They might seem simple at first, but they hide a lot of tricky patterns. Here’s how you can **attack any string problem** like a pro.

---

## 1️⃣ Understand the Problem Deeply

Before writing code, always **ask yourself**:

* What’s the input? (Length? Characters? Constraints?)
* What’s the output? (String? Number? Boolean?)
* Are there **repeating patterns**?
* Can I **solve it in O(n)** or do I need sorting/hashmaps?

**Example:** "Given a string, return the longest substring without repeating characters."

* Input: `"abcabcbb"`
* Output: `"abc"`
* Observation: Sliding window is likely useful.

---

## 2️⃣ Identify the Technique

String problems usually fall into one of these categories:

### a) **Two-Pointers / Sliding Window**

* **Used for:** Substrings, palindromes, anagrams.
* **Trick:** Maintain a window `[start, end]` and move it according to conditions.

**Example:** Longest substring without repeating characters.

```cpp
int lengthOfLongestSubstring(string s) {
    vector<int> freq(256, 0);
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.size(); right++) {
        freq[s[right]]++;
        while (freq[s[right]] > 1) {
            freq[s[left]]--;
            left++;
        }
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

---

### b) **HashMap / Frequency Counting**

* **Used for:** Frequency sort, anagrams, next greater element, character counts.
* **Trick:** Count characters, then use sorting or hash logic.

**Example:** Frequency sort (high frequency first)

```cpp
unordered_map<char,int> freq;
for(char c:s) freq[c]++;
vector<pair<char,int>> v(freq.begin(), freq.end());
sort(v.begin(), v.end(), [](auto &a, auto &b){return a.second>b.second;});
string result="";
for(auto &p:v) result += string(p.second,p.first);
```

---

### c) **Dynamic Programming (DP)**

* **Used for:** Palindromes, subsequences, edit distance.
* **Trick:** Think **"can I reduce this problem to smaller substrings?"**

**Example:** Longest Palindromic Substring

* Expand around center
* Or DP table `dp[i][j] = true if s[i..j] is palindrome`

```cpp
int n = s.size();
vector<vector<bool>> dp(n, vector<bool>(n,false));
int start=0, maxLen=1;

for(int i=0;i<n;i++) dp[i][i]=true; // single char

for(int len=2; len<=n; len++){
    for(int i=0;i<=n-len;i++){
        int j=i+len-1;
        if(s[i]==s[j] && (len==2 || dp[i+1][j-1])){
            dp[i][j]=true;
            if(len>maxLen){start=i; maxLen=len;}
        }
    }
}
```

---

### d) **Stack / Monotonic Stack**

* **Used for:** Next greater element, valid parentheses, substring patterns.
* **Trick:** Use stack to **remember candidates**, pop when condition fails.

**Example:** Valid Parentheses

```cpp
stack<char> st;
for(char c:s){
    if(c=='(') st.push(c);
    else if(!st.empty() && st.top()=='(') st.pop();
    else return false;
}
return st.empty();
```

---

### e) **String Hashing / Sliding + Set**

* **Used for:** Substring matching, duplicate substring detection.
* Rolling hash, Rabin-Karp, or simple set check.

---

## 3️⃣ Common Patterns You Must Master

1. **Sliding Window**: Longest substring, anagrams, min window substring
2. **Two-Pointer Palindrome Check**: Expand from center, reverse pointers
3. **Frequency Map Sorting**: Top K frequent characters, frequency sort
4. **Stack-Based Matching**: Parentheses, next greater character, nested patterns
5. **Dynamic Programming on Substrings**: LPS (Longest Palindromic Substring), edit distance
6. **Greedy with Sorting**: Lexicographical order problems

---

## 4️⃣ Step-by-Step Approach to Solve Any String Problem

1. **Read the problem carefully.**
2. **Identify the type** (sliding window, hashmap, DP, stack).
3. **Think of brute-force first** (understand all cases).
4. **Optimize** using patterns above.
5. **Write clean code**, test on edge cases:

   * Empty string
   * Single character
   * Repeating characters
   * Maximum length strings

---

## 5️⃣ Extra Tips

* Always know ASCII / lowercase/uppercase ranges.
* Use `unordered_map` for O(1) average frequency counting.
* Know STL tricks:

  * `reverse(s.begin(), s.end())`
  * `sort(s.begin(), s.end())`
  * `s.substr(start, length)`

