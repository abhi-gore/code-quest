# Week 1: Arrays & Strings - Theory & Patterns

## Core Concepts

### Arrays in Java
- **Fixed size** data structure
- **Contiguous memory** allocation
- **O(1)** random access by index
- **Declaration**: `int[] arr = new int[size];` or `int[] arr = {1, 2, 3};`

### ArrayList in Java
- **Dynamic size** (resizable)
- Built on top of arrays
- **Declaration**: `ArrayList<Integer> list = new ArrayList<>();`
- Common methods: `add()`, `get()`, `set()`, `remove()`, `size()`

### Strings in Java
- **Immutable** - every modification creates a new string
- Use **StringBuilder** for multiple modifications (mutable)
- Common methods: `charAt()`, `substring()`, `length()`, `toCharArray()`

---
## Essential Patterns for Arrays

### 1. Two Pointers Technique
**When to use**: Sorted arrays, palindromes, pairs with target sum

**Pattern**:
```java
// Same direction
int left = 0, right = 0;
while (right < arr.length) {
    // expand window or process
    right++;
}

// Opposite direction
int left = 0, right = arr2.length - 1;
while (left < right) {
    // process from both ends
    if (condition) left++;
    else right--;
}
```

**Use cases**:
- Two Sum in sorted array
- Remove duplicates from sorted array
- Container with most water
- Valid palindrome

---

### 2. Sliding Window
**When to use**: Subarrays/substrings with constraints, fixed/variable window size

**Pattern**:
```java
// Fixed window
int windowSum = 0;
for (int i = 0; i < k; i++) {
    windowSum += arr[i];
}
int maxSum = windowSum;
for (int i = k; i < arr.length; i++) {
    windowSum = windowSum - arr[i-k] + arr[i];
    maxSum = Math.max(maxSum, windowSum);
}

// Variable window
int left = 0, right = 0, sum = 0;
while (right < arr.length) {
    sum += arr[right];
    while (sum > target) {
        sum -= arr[left];
        left++;
    }
    right++;
}
```

**Use cases**:
- Maximum sum subarray of size K
- Longest substring without repeating characters
- Minimum window substring
- Longest subarray with sum ≤ K

---

### 3. Prefix Sum
**When to use**: Range sum queries, subarray sum problems

**Pattern**:
```java
int[] prefixSum = new int[arr.length + 1];
for (int i = 0; i < arr.length; i++) {
    prefixSum[i + 1] = prefixSum[i] + arr[i];
}
// Sum from index i to j = prefixSum[j+1] - prefixSum[i]
```

**Use cases**:
- Subarray sum equals K
- Product of array except self
- Range sum query

---

### 4. Fast & Slow Pointers
**When to use**: Cycle detection, finding middle element, in-place modifications

**Pattern**:
```java
int slow = 0, fast = 0;
while (fast < arr.length && fast + 1 < arr.length) {
    slow++;
    fast += 2;
}
// slow is at middle
```

**Use cases**:
- Find cycle in array
- Find middle element
- Remove nth node from end

---

### 5. In-Place Array Manipulation
**When to use**: O(1) space constraint, modify array without extra space

**Pattern**:
```java
// Swap elements
int temp = arr[i];
arr[i] = arr[j];
arr[j] = temp;

// Use array itself as hash (when values are in range)
for (int i = 0; i < arr.length; i++) {
    int index = Math.abs(arr[i]) - 1;
    arr[index] = -Math.abs(arr[index]); // mark as visited
}
```

**Use cases**:
- Move zeroes to end
- Sort colors (Dutch National Flag)
- Find duplicates in array

---

## Essential Patterns for Strings

### 1. Character Frequency Map
**When to use**: Anagrams, character counting, permutation problems

**Pattern**:
```java
Map<Character, Integer> freqMap = new HashMap<>();
for (char c : s.toCharArray()) {
    freqMap.put(c, freqMap.getOrDefault(c, 0) + 1);
}

// Or use array for lowercase letters only
int[] freq = new int[26];
for (char c : s.toCharArray()) {
    freq[c - 'a']++;
}
```

**Use cases**:
- Valid anagram
- Group anagrams
- First unique character

---

### 2. String Building (StringBuilder)
**When to use**: Multiple string modifications, concatenations

**Pattern**:
```java
StringBuilder sb = new StringBuilder();
for (char c : s.toCharArray()) {
    if (condition) {
        sb.append(c);
    }
}
return sb.toString();

// Reverse
sb.reverse();
```

**Use cases**:
- Reverse string
- Remove duplicates
- String compression

---

### 3. Two Pointers for Strings
**When to use**: Palindromes, reversing, comparing from both ends

**Pattern**:
```java
int left = 0, right = s.length() - 1;
while (left < right) {
    if (s.charAt(left) != s.charAt(right)) {
        return false; // not palindrome
    }
    left++;
    right--;
}
```

**Use cases**:
- Valid palindrome
- Reverse words in string
- Longest palindromic substring

---

### 4. Sliding Window for Strings
**When to use**: Substring problems with constraints

**Pattern**:
```java
Map<Character, Integer> map = new HashMap<>();
int left = 0, right = 0, counter = 0;
while (right < s.length()) {
    char c = s.charAt(right);
    map.put(c, map.getOrDefault(c, 0) + 1);
    if (map.get(c) == 1) counter++;
    
    while (counter > k) { // shrink window
        char leftChar = s.charAt(left);
        map.put(leftChar, map.get(leftChar) - 1);
        if (map.get(leftChar) == 0) counter--;
        left++;
    }
    right++;
}
```

**Use cases**:
- Longest substring with K distinct characters
- Minimum window substring
- Longest repeating character replacement

---

## Time Complexity Cheat Sheet

| Operation | Array | ArrayList | String | StringBuilder |
|-----------|-------|-----------|--------|---------------|
| Access by index | O(1) | O(1) | O(1) | O(1) |
| Insert at end | - | O(1)* | - | O(1)* |
| Insert at middle | - | O(n) | - | O(n) |
| Delete | - | O(n) | - | O(n) |
| Search | O(n) | O(n) | O(n) | - |
| Concatenation | - | - | O(n) | O(1)* |

*Amortized time complexity

---

## Common Edge Cases to Remember

1. **Empty array/string**: `arr.length == 0` or `s.isEmpty()`
2. **Single element**: `arr.length == 1`
3. **All elements same**: `[5,5,5,5,5]`
4. **Already sorted**: `[1,2,3,4,5]`
5. **Reverse sorted**: `[5,4,3,2,1]`
6. **Duplicates**: `[1,2,2,3,3,3]`
7. **Negative numbers**: `[-5,-2,0,3,7]`
8. **Integer overflow**: Use `long` for sums
9. **Null inputs**: Check `arr == null` before `arr.length`
10. **Whitespace in strings**: `" hello "` vs `"hello"`

---

## Java-Specific Tips

### Arrays
```java
// Create and initialize
int[] arr = new int[]{1, 2, 3};
int[] arr2 = {1, 2, 3}; // shorthand

// Copy array
int[] copy = Arrays.copyOf(arr, arr.length);
int[] copy2 = arr.clone();

// Sort
Arrays.sort(arr); // ascending
Arrays.sort(arr, Collections.reverseOrder()); // descending (Integer[] only)

// Fill
Arrays.fill(arr, -1);

// Convert to string
System.out.println(Arrays.toString(arr));
```

### ArrayList
```java
// Create
ArrayList<Integer> list = new ArrayList<>();
List<Integer> list2 = new ArrayList<>(); // preferred interface type

// Convert array to list
Integer[] arr = {1, 2, 3};
List<Integer> list = Arrays.asList(arr); // fixed size
List<Integer> list2 = new ArrayList<>(Arrays.asList(arr)); // mutable

// Convert list to array
Integer[] arr = list.toArray(new Integer[0]);

// Sort
Collections.sort(list);
Collections.sort(list, Collections.reverseOrder());
```

### Strings
```java
// Create
String s = "hello";
String s2 = new String("hello"); // avoid this

// Important methods
s.charAt(0);           // 'h'
s.substring(1, 4);     // "ell" (end exclusive)
s.indexOf('e');        // 1
s.length();            // 5
s.toCharArray();       // char[]
s.split(" ");          // String[]
s.trim();              // remove leading/trailing whitespace
s.toLowerCase();       // "hello"
s.toUpperCase();       // "HELLO"
s.replace('l', 'x');   // "hexxo"

// StringBuilder
StringBuilder sb = new StringBuilder();
sb.append("hello");
sb.append(' ');
sb.append("world");
sb.reverse();
sb.deleteCharAt(0);
sb.insert(5, "!");
String result = sb.toString();
```

### Character operations
```java
Character.isDigit('5');           // true
Character.isLetter('a');          // true
Character.isLetterOrDigit('a');   // true
Character.isWhitespace(' ');      // true
Character.toLowerCase('A');       // 'a'
Character.toUpperCase('a');       // 'A'

// Convert char to int
int digit = c - '0';  // '5' -> 5
int letterIndex = c - 'a';  // 'c' -> 2
```

---

## Problem-Solving Framework

1. **Understand the problem**
   - Read carefully, identify inputs/outputs
   - Ask clarifying questions
   - Think about edge cases

2. **Plan your approach**
   - Identify the pattern (Two Pointers? Sliding Window? HashMap?)
   - Think about time/space complexity
   - Consider brute force first, then optimize

3. **Write pseudocode** (optional but helpful)
   - Outline the logic before coding

4. **Implement**
   - Write clean, readable code
   - Use meaningful variable names
   - Add comments for complex logic

5. **Test**
   - Test with example cases
   - Test edge cases
   - Trace through the code mentally

6. **Analyze complexity**
   - Time: O(?)
   - Space: O(?)

---

## Next Steps

1. Review this theory document
2. Open `problems.md` for curated problem list
3. Start with Easy problems, move to Medium
4. Write solutions in `solutions/` folder
5. Track progress in `progress.md`

Good luck! 🚀
