# Intuition - Ver 1

The most straightforward way to solve this problem is to check every possible pair of numbers in the array. For each element, we calculate the value needed to reach the target and then search the remaining elements to see if that value exists.

Since the problem guarantees exactly one valid answer, we can return the indices immediately once a matching pair is found.

# Approach

1. Iterate through the array using the first index `i`.
2. For each element, calculate the complement value:

   `complement = target - nums[i]`

3. Search the rest of the array using a second index `j` starting from `i + 1`.
4. If `nums[j]` equals the complement, return the indices `[i, j]`.
5. If no pair is found, return an empty array (although according to the problem constraints, a valid answer always exists).

# Complexity

- Time complexity:

$$O(n^2)$$

For each element, we may need to scan the remaining elements of the array.

- Space complexity:

$$O(1)$$

Only a few extra variables are used regardless of the input size.

# Code

```csharp
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        for (int i = 0; i < nums.Length; i++) {
            int complement = target - nums[i];

            for (int j = i + 1; j < nums.Length; j++) {
                if (nums[j] == complement) {
                    return new int[] { i, j };
                }
            }
        }

        return new int[] {};
    }
}
```

# Intuition - Ver 2

The brute-force solution works, but it repeatedly scans the array to find the complement of each number. This results in a lot of unnecessary comparisons.

To speed up the search process, we can transform the array into a collection of `(value, originalIndex)` pairs and sort it by value. Once the data is sorted, Binary Search can be used to find the complement much faster than a linear scan.

Since sorting changes the original order of the elements, storing the original index alongside each value allows us to return the correct indices required by the problem.

# Approach

1. Create a new array of `(value, originalIndex)` pairs.
2. Sort the array by value.
3. For each element:
   - Calculate the complement.
   - Use Binary Search to search for the complement in the remaining portion of the sorted array.
4. If a match is found:
   - Return the two original indices.
5. Continue until the valid pair is found.

# Complexity

- Time complexity:

$$O(n \log n)$$

- Building the pair array: $$O(n)$$
- Sorting the array: $$O(n \log n)$$
- Performing Binary Search for each element: $$O(n \log n)$$

Overall:

$$O(n \log n)$$

- Space complexity:

$$O(n)$$

An additional array is required to store `(value, originalIndex)` pairs.

# Code

```csharp
public class Solution
{
    public int[] TwoSum(int[] nums, int target)
    {
        var pairs = new (int Value, int Index)[nums.Length];

        for (int i = 0; i < nums.Length; i++)
        {
            pairs[i] = (nums[i], i);
        }

        Array.Sort(pairs, (a, b) => a.Value.CompareTo(b.Value));

        for (int i = 0; i < pairs.Length; i++)
        {
            int complement = target - pairs[i].Value;

            int left = i + 1;
            int right = pairs.Length - 1;

            while (left <= right)
            {
                int mid = left + (right - left) / 2;

                if (pairs[mid].Value == complement)
                {
                    return new int[]
                    {
                        pairs[i].Index,
                        pairs[mid].Index
                    };
                }

                if (pairs[mid].Value < complement)
                {
                    left = mid + 1;
                }
                else
                {
                    right = mid - 1;
                }
            }
        }

        return new int[] { };
    }
}
```

# Intuition - Ver 3

In Version 2, sorting allowed us to replace the inner linear search with Binary Search.

However, after sorting the array, we can take advantage of another observation: because the values are ordered, we can move two pointers from both ends of the array and eliminate impossible candidates in a single pass.

This removes the need to perform a Binary Search for every element while still keeping the ability to recover the original indices.

# Approach

1. Transform the array into `(value, originalIndex)` pairs.
2. Sort the pairs by value.
3. Initialize two pointers:
   - `left` at the beginning.
   - `right` at the end.
4. Calculate the sum of the two values:
   - If the sum equals the target, return their original indices.
   - If the sum is greater than the target, move `right` leftward.
   - If the sum is smaller than the target, move `left` rightward.
5. Repeat until the pair is found.

# Complexity

- Time complexity:

$$O(n \log n)$$

- Building the pair array: $$O(n)$$
- Sorting: $$O(n \log n)$$
- Two-pointer scan: $$O(n)$$

Overall:

$$O(n \log n)$$

# Space complexity

$$O(n)$$

An additional array is used to store the `(value, originalIndex)` pairs.

# Code

```csharp
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        var pairs = new (int Value, int Index)[nums.Length];

        for (int i = 0; i < nums.Length; i++) {
            pairs[i] = (nums[i], i);
        }

        Array.Sort(pairs, (a, b) => a.Value.CompareTo(b.Value));

        int left = 0;
        int right = pairs.Length - 1;

        while (left < right) {
            int sum = pairs[left].Value + pairs[right].Value;

            if (sum == target) {
                return new int[] {
                    pairs[left].Index,
                    pairs[right].Index
                };
            }

            if (sum > target)
                right--;
            else
                left++;
        }

        return new int[] { };
    }
}
```

# Intuition - Ver 4

Both Version 2 and Version 3 improved the search process by sorting the array first. However, sorting introduces an unavoidable `O(n log n)` cost.

The real goal is not sorting the data, but finding the complement as quickly as possible.

Instead of reordering the array, we can store previously visited values in a hash table. For each number, we immediately check whether its complement has already been seen.

This allows us to find the answer in a single pass through the array.

# Approach

1. Create an empty dictionary:
   - key = value
   - value = original index
2. Iterate through the array.
3. For each number:
   - Compute its complement:
     `target - nums[i]`
   - Check whether the complement already exists in the dictionary.
4. If found:
   - Return the stored index and the current index.
5. Otherwise:
   - Store the current value and its index in the dictionary.
6. Continue until the answer is found.

# Complexity

- Time complexity:

$$O(n)$$

Each element is visited once, and dictionary lookup is approximately $$O(1)$$ on average.

- Space complexity:

$$O(n)$$

In the worst case, the dictionary may store all elements.

# Code

```csharp
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        Dictionary<int, int> seen = new();

        for (int i = 0; i < nums.Length; i++) {
            int complement = target - nums[i];

            if (seen.ContainsKey(complement)) {
                return new int[] {
                    seen[complement],
                    i
                };
            }

            seen[nums[i]] = i;
        }

        return new int[] { };
    }
}
```