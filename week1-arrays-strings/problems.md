# Week 1: Arrays & Strings - LeetCode Problems

## Learning Path
- Days 1-2: Easy problems (build confidence)
- Days 3-4: More Easy + first Medium problems
- Days 5-6: Medium problems
- Day 7: Hard problem + review

**Target**: 15-20 problems this week

---

## Easy Problems (Days 1-2)

### Arrays - Easy

1. **[217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)**
   - Pattern: HashSet
   - Concept: Check duplicates using Set
   - Time: O(n), Space: O(n)

2. **[1. Two Sum](https://leetcode.com/problems/two-sum/)**
   - Pattern: HashMap
   - Concept: Store complement in map
   - Time: O(n), Space: O(n)
   - 🔥 **Very important for interviews**

3. **[27. Remove Element](https://leetcode.com/problems/remove-element/)**
   - Pattern: Two Pointers
   - Concept: In-place modification
   - Time: O(n), Space: O(1)

4. **[26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)**
   - Pattern: Two Pointers
   - Concept: Slow-fast pointer for in-place
   - Time: O(n), Space: O(1)

5. **[283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)**
   - Pattern: Two Pointers
   - Concept: Move non-zero elements forward
   - Time: O(n), Space: O(1)

### Strings - Easy

6. **[125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)**
   - Pattern: Two Pointers
   - Concept: Compare from both ends
   - Time: O(n), Space: O(1)

7. **[242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)**
   - Pattern: HashMap/Array frequency
   - Concept: Character counting
   - Time: O(n), Space: O(1)

8. **[344. Reverse String](https://leetcode.com/problems/reverse-string/)**
   - Pattern: Two Pointers
   - Concept: Swap characters
   - Time: O(n), Space: O(1)

9. **[387. First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/)**
   - Pattern: HashMap
   - Concept: Frequency map + linear scan
   - Time: O(n), Space: O(1)

10. **[13. Roman to Integer](https://leetcode.com/problems/roman-to-integer/)**
    - Pattern: HashMap + Logic
    - Concept: Map values and handle subtraction cases
    - Time: O(n), Space: O(1)

---

## Medium Problems (Days 3-5)

### Arrays - Medium

11. **[121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)**
    - Pattern: One Pass / Kadane's variant
    - Concept: Track min price and max profit
    - Time: O(n), Space: O(1)
    - 🔥 **Very common interview question**

12. **[53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)**
    - Pattern: Kadane's Algorithm
    - Concept: Dynamic programming / greedy
    - Time: O(n), Space: O(1)
    - 🔥 **Must know algorithm**

13. **[560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)**
    - Pattern: Prefix Sum + HashMap
    - Concept: Store prefix sums and find target
    - Time: O(n), Space: O(n)
    - 🔥 **Important pattern**

14. **[11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/)**
    - Pattern: Two Pointers
    - Concept: Move pointer with smaller height
    - Time: O(n), Space: O(1)

15. **[15. 3Sum](https://leetcode.com/problems/3sum/)**
    - Pattern: Two Pointers + Sorting
    - Concept: Fix one element, two pointer for rest
    - Time: O(n²), Space: O(1)
    - 🔥 **Very important - variations asked frequently**

16. **[75. Sort Colors](https://leetcode.com/problems/sort-colors/)**
    - Pattern: Dutch National Flag / Three Pointers
    - Concept: In-place partitioning
    - Time: O(n), Space: O(1)

### Strings - Medium

17. **[3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)**
    - Pattern: Sliding Window + HashSet
    - Concept: Expand/contract window
    - Time: O(n), Space: O(min(n,m))
    - 🔥 **Classic sliding window problem**

18. **[5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)**
    - Pattern: Expand Around Center
    - Concept: Check odd and even length palindromes
    - Time: O(n²), Space: O(1)
    - 🔥 **Very popular interview question**

19. **[49. Group Anagrams](https://leetcode.com/problems/group-anagrams/)**
    - Pattern: HashMap + Sorting/Frequency
    - Concept: Use sorted string or freq array as key
    - Time: O(n*k*log k), Space: O(n*k)

20. **[424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)**
    - Pattern: Sliding Window
    - Concept: Track max frequency in window
    - Time: O(n), Space: O(1)

---

## Hard Problems (Day 6-7) - Challenge Yourself

### Arrays - Hard

21. **[42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)**
    - Pattern: Two Pointers
    - Concept: Track max height from left and right
    - Time: O(n), Space: O(1)
    - 🔥 **Classic hard problem - prepare well**

### Strings - Hard

22. **[76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)**
    - Pattern: Sliding Window + HashMap
    - Concept: Expand to include all, contract to minimize
    - Time: O(n+m), Space: O(m)
    - 🔥 **Most popular sliding window hard problem**

---

## Bonus Problems (If time permits)

### Arrays
- **[238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)** - Prefix/Suffix products
- **[152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)** - Track min and max
- **[48. Rotate Image](https://leetcode.com/problems/rotate-image/)** - Matrix manipulation
- **[54. Spiral Matrix](https://leetcode.com/problems/spiral-matrix/)** - Boundary simulation

### Strings
- **[20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)** - Stack (good to know)
- **[8. String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/)** - Edge case handling
- **[438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)** - Sliding window
- **[567. Permutation in String](https://leetcode.com/problems/permutation-in-string/)** - Sliding window

---

## Daily Schedule Suggestion

### Day 1 (Arrays Easy)
- Problems: 217, 1, 27
- Focus: HashMap, HashSet basics

### Day 2 (Arrays Easy + Strings Easy)
- Problems: 26, 283, 125, 242
- Focus: Two pointers technique

### Day 3 (Strings Easy + Arrays Medium)
- Problems: 344, 387, 121, 53
- Focus: Kadane's algorithm

### Day 4 (Arrays Medium)
- Problems: 560, 11, 15
- Focus: Prefix sum, two pointers advanced

### Day 5 (Strings Medium)
- Problems: 3, 5, 49
- Focus: Sliding window, expand around center

### Day 6 (Strings Medium + Hard intro)
- Problems: 424, 42 (attempt)
- Focus: Advanced sliding window

### Day 7 (Hard + Review)
- Problems: 76 (attempt)
- Review: Revisit problems you struggled with

---

## Tips for Success

1. **Start with Easy** - Don't skip to Medium immediately
2. **Time yourself** - Spend 20-30 min max before looking at hints
3. **Understand, don't memorize** - Focus on the pattern
4. **Write it out** - Code it in your IDE/editor
5. **Test thoroughly** - Run multiple test cases
6. **Review solutions** - Even if you solved it, check other approaches
7. **Revisit hard problems** - Come back after a few days

---

## Pattern Recognition Guide

When you see:
- **"Find pair/triplet with sum"** → Two Pointers (sorted) or HashMap
- **"Subarray/substring with constraint"** → Sliding Window
- **"Count subarrays with sum K"** → Prefix Sum + HashMap
- **"Remove duplicates in-place"** → Two Pointers (slow-fast)
- **"Check anagram/permutation"** → HashMap or Frequency Array
- **"Palindrome"** → Two Pointers (opposite ends)
- **"Maximum/minimum in subarray"** → Sliding Window or Kadane's

---

## Resources

- [LeetCode Patterns](https://seanprashad.com/leetcode-patterns/)
- [NeetCode 150](https://neetcode.io/practice) - Curated list with video solutions
- [Striver's SDE Sheet](https://takeuforward.org/interviews/strivers-sde-sheet-top-coding-interview-problems/)

Good luck with your practice! 🚀
