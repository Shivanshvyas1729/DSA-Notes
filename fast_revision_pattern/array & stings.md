## Pattern 1: Two Pointers

The two-pointer technique solves problems on linear data structures (arrays, strings) by leveraging sorted order or spatial boundaries to reduce time complexity from $O(n^2)$ to $O(n)$ with $O(1)$ extra space.

---

### 1. Core Template

#### Converging Pointers (Opposite Ends)

Used when the input is sorted or when partitioning elements from both edges inward. Preserved directly from your `twoSum` / `segregate0and1` implementation.

```python
class Solution:
    def twoPointer(self, numbers: list[int], target: int) -> list[int]:
        i = 0
        j = len(numbers) - 1

        while i < j:
            if numbers[i] + numbers[j] == target:
                return [i + 1, j + 1]

            elif numbers[i] + numbers[j] > target:
                j -= 1

            elif numbers[i] + numbers[j] < target:
                i += 1

        return []

```

---

### 2. Variants

#### Variant A: Fixed Outer Loop with Inner Converging Pointers ($K$-Sum Pattern)

Used for 3Sum, 3Sum Closest, and Triplets with Smaller Sum. Preserves your exact loop variables (`i`, `j`, `k`, `total`, `result`).

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        n = len(nums)
        result = []
        nums.sort()

        for i in range(n - 2):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            j, k = i + 1, n - 1
            while j < k:
                total = nums[i] + nums[j] + nums[k]
                if total == 0:
                    result.append([nums[i], nums[j], nums[k]])
                    j += 1
                    k -= 1

                    while j < k and nums[j] == nums[j - 1]:
                        j += 1

                    while j < k and nums[k] == nums[k + 1]:
                        k -= 1

                elif total > 0:
                    k -= 1

                else:
                    j += 1

        return result

```

For **Count Triplets with Smaller Sum**, the inner pointer update changes to:

```python
if total >= sum:
    k -= 1
else:
    count += k - j
    j += 1

```

#### Variant B: In-Place Partitioning / Swapping (Dutch National Flag)

Used for segregating 0s, 1s, and 2s in-place. Preserves your exact pointer names (`low`, `mid`, `high`).

```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        n = len(nums)
        low = 0
        mid = 0
        high = n - 1

        while mid <= high:
            if nums[mid] == 0:
                nums[mid], nums[low] = nums[low], nums[mid]
                low += 1
                mid += 1

            elif nums[mid] == 2:
                nums[mid], nums[high] = nums[high], nums[mid]
                high -= 1

            else:
                mid += 1

        return nums

```

For **Segregate 0s and 1s**, your 2-pointer partition structure applies:

```python
class Solution:
    def segregate0and1(self, arr):
        left = 0
        right = len(arr) - 1

        while left < right:
            if arr[left] == 0:
                left += 1

            elif arr[right] == 1:
                right -= 1

            else:
                arr[left], arr[right] = arr[right], arr[left]
                left += 1
                right -= 1

        return arr

```

#### Variant C: Split & Merge / Boundary Traversal

Used when separating and merging arrays (like positive and negative elements in `sortedSquares`).

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        pos = []
        neg = []
        for i in nums:
            if i > 0:
                pos.append(i)
            else:
                neg.append(i)

        if len(neg) == 0:
            return [i**2 for i in nums]

        if len(pos) == 0:
            return [i**2 for i in nums][::-1]

        neg = [i**2 for i in neg][::-1]
        pos = [i**2 for i in pos]
        res = []
        n, m = len(pos), len(neg)
        i, j = 0, 0
        while i < n and j < m:
            if pos[i] >= neg[j]:
                res.append(neg[j])
                j += 1
            else:
                res.append(pos[i])
                i += 1

        while i < n:
            res.append(pos[i])
            i += 1
        while j < m:
            res.append(neg[j])
            j += 1

        return res

```

---

### 3. Things to Remember

* **Duplicate Handling in 3Sum:**
Skip duplicate elements at both outer loop level (`i > 0 and nums[i] == nums[i-1]`) and converging pointers level (`nums[j] == nums[j-1]` and `nums[k] == nums[k+1]`). Advance `j` and `k` first, then skip duplicates.
* **Triplet Count Math:**
In `Triplets with Smaller Sum`, because `nums` is sorted, if `nums[i] + nums[j] + nums[k] < sum`, all elements from index `j + 1` up to `k` paired with `nums[i]` and `nums[j]` will also be strictly less than `sum`. Hence, add `k - j` directly to `count`.
* **Dutch National Flag Asymmetry:**
When `nums[mid] == 0`, increment both `low` and `mid` because the swapped element from `low` has already been inspected. When `nums[mid] == 2`, only decrement `high`—the swapped element coming from `high` has not been inspected yet.

---

### 4. Additional Crucial Notes

* **Sorting Prerequisite:** The converging 2-pointer approach (`i += 1` on smaller sum, `j -= 1` on larger sum) only works on monotonically sorted arrays. If unsorted, sort first ($O(n \log n)$).
* **Pointer Collision:** Use `while left < right` when pairing two distinct items. Use `while mid <= high` when every single index must be partitioned in-place.

---

### 5. Problems & Links

* [LeetCode 167: Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
* [GeeksforGeeks: Segregate 0s and 1s](https://www.geeksforgeeks.org/problems/segregate-0s-and-1s5106/1)
* [LeetCode 977: Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)
* [LeetCode 15: 3Sum](https://leetcode.com/problems/3sum/)
* [LeetCode 16: 3Sum Closest](https://leetcode.com/problems/3sum-closest/)
* [GeeksforGeeks: Triplets with Smaller Sum](https://www.geeksforgeeks.org/problems/count-triplets-with-sum-smaller-than-x5549/1)
* [LeetCode 75: Sort Colors](https://leetcode.com/problems/sort-colors/)

---

---

## Pattern 2: Sliding Window

Maintains a contiguous window `[left, right]`. `right` expands the window by ingesting incoming elements, and `left` contracts the window when constraints are met or violated.

---

### 1. Core Template

#### Dynamic Window (Hash Map Frequency Tracking)

Used for finding the longest or exact substring/subarray condition (e.g., `longestKSubstr`, `totalFruit`, `lengthOfLongestSubstring`). Preserves your exact variables (`left`, `right`, `freq`, `max_length`).

```python
class Solution:
    def dynamicSlidingWindow(self, s: str, k: int) -> int:
        n = len(s)
        left = 0
        freq = {}
        max_length = -1  # or 0 depending on problem

        for right in range(n):
            freq[s[right]] = freq.get(s[right], 0) + 1

            # Condition violation check
            while len(freq) > k:
                freq[s[left]] -= 1
                if freq[s[left]] == 0:
                    del freq[s[left]]
                left += 1

            if len(freq) == k:
                max_length = max(max_length, right - left + 1)

        return max_length

```

---

### 2. Variants

#### Variant A: Fixed Size Window ($K$)

Window size remains strictly constant ($K$). Preserves your exact variable names (`window_sum`, `max_sum`).

```python
class Solution:
    def maxSubarraySum(self, arr, k):
        n = len(arr)

        if n < k:
            return 0

        window_sum = sum(arr[:k])
        max_sum = window_sum
        for i in range(k, n):
            window_sum = window_sum + arr[i] - arr[i - k]
            max_sum = max(window_sum, max_sum)

        return max_sum

```

#### Variant B: Dynamic Window (Minimum Length Subarray)

Expands `right` to accumulate the target sum, then contracts `left` inside a `while` loop as long as the condition holds to minimize length. Preserves your exact code structure from `minSubArrayLen`.

```python
class Solution:
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:
        left = 0
        n = len(nums)
        window_sum = 0
        min_len = float("inf")

        for right in range(n):
            window_sum += nums[right]
            while window_sum >= target:
                min_len = min(min_len, right - left + 1)
                window_sum -= nums[left]
                left += 1

        return min_len if min_len != float("inf") else 0

```

#### Variant C: Dynamic Window with Set

Used for unique characters detection without storing frequencies. Preserves your exact names (`char_set`, `left`, `max_len`).

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        n = len(s)
        char_set = set()
        left = 0
        max_len = 0

        for right in range(n):
            while s[right] in char_set:
                char_set.remove(s[left])
                left += 1

            char_set.add(s[right])
            max_len = max(max_len, right - left + 1)

        return max_len

```

#### Variant D: Fast-Forward Window (Last Seen Index Map)

Skips step-by-step `left` increments by jumping directly past the duplicate character's last seen index. Preserves your exact code from solution 3 of `lengthOfLongestSubstring`.

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_seen = {}
        left = 0
        max_length = 0

        for right, char in enumerate(s):
            if char in last_seen and last_seen[char] >= left:
                left = last_seen[char] + 1
            last_seen[char] = right
            max_length = max(max_length, right - left + 1)

        return max_length

```

---

### 3. Things to Remember

* **Map Key Deletion:**
When reducing frequency, if `freq[s[left]] == 0`, you must execute `del freq[s[left]]`. Otherwise, `len(freq)` will still count keys with `0` value, corrupting conditions like `len(freq) > k` or `len(freq) > 2`.
* **Last-Seen Index Verification:**
In `last_seen[char] >= left`, the check `>= left` is mandatory. It prevents `left` from moving backwards to an index seen earlier outside the active window.
* **Length Calculation:**
Length of any contiguous window bounded by indices `left` and `right` inclusive is always `right - left + 1`.

---

### 4. Additional Crucial Notes

* **Monotonicity Requirement for Subarrays:** Dynamic sliding window for sum (like `minSubArrayLen`) works because all numbers are positive, guaranteeing that adding elements increases `window_sum` and removing elements decreases it. If negative numbers exist, sliding window fails and requires a Prefix Sum + Hash Map approach instead.
* **Amortized $O(n)$ Time:** While the inner `while` loop runs inside the `for` loop, each pointer (`left` and `right`) traverses the array at most once, making the overall time complexity $O(n)$.

---

### 5. Problems & Links

* [GeeksforGeeks: Max Sum Subarray of Size K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)
* [LeetCode 209: Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)
* [GeeksforGeeks: Longest Substring with K Uniques](https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1)
* [LeetCode 904: Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)
* [LeetCode 3: Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
