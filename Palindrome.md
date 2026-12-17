# Intuition - String Comparison Using Two Pointers

A palindrome number reads the same forward and backward.

My initial idea is to convert the integer into a string and compare its characters from both ends.

If the number is negative, we can immediately return `false` because the minus sign makes it impossible to be a palindrome.

# Approach

We use the **Two Pointers** technique to check whether the number is a palindrome.

1. **Handle negative numbers:** Return `false` if `x < 0`.
2. **Convert to string:** Use `x.ToString()` to represent the number as a sequence of characters.
3. **Initialize two pointers:**
   - `left` starts at the beginning of the string.
   - `right` starts at the end of the string.
4. **Compare characters:**
   - If `digits[left] != digits[right]`, return `false`.
   - Otherwise, move both pointers toward the center.
5. **Return `true`:** If all corresponding characters match, the number is a palindrome.

# Complexity

Let `n` be the number of digits in `x`.

- **Time complexity: $$O(n)$$**

  Converting the integer to a string takes O(n) time, and the two-pointer comparison takes at most O(n/2) time.

  Therefore, the overall time complexity is O(n).

- **Space complexity: $$O(n)$$**

  Converting the integer to a string requires O(n) additional space.

  The two pointers only require O(1) space.

  Therefore, the overall space complexity is O(n).

# Code

```csharp
public class Solution
{
    public bool IsPalindrome(int x)
    {
        if (x < 0)
            return false;

        string digits = x.ToString();

        int left = 0;
        int right = digits.Length - 1;

        while (left < right)
        {
            if (digits[left] != digits[right])
                return false;

            left++;
            right--;
        }

        return true;
    }
}
```

# Palindrome Number - Mathematical Approach Using Integer Reversal - O(1) Space

## Intuition

A palindrome number reads the same forward and backward.

Instead of converting the integer into a string, we can use mathematical operations to reverse its digits and compare the reversed number with the original.

My idea is to create a temporary variable to preserve the original input and another variable to construct the reversed number.

If the number is negative, we can immediately return `false`, since the minus sign makes it impossible to be a palindrome.

## Approach

We use **Integer Reversal** to determine whether the given number is a palindrome.

1. **Handle negative numbers:** Return `false` if `x < 0`.

2. **Initialize variables:**
   - `temp` stores a copy of the original number.
   - `reversed` starts at `0` and stores the reversed number.

3. **Reverse the integer:**
   - Use `temp % 10` to extract the last digit.
   - Update `reversed` using `reversed = reversed * 10 + temp % 10`.
   - Use `temp /= 10` to remove the last digit.
   - Repeat until `temp` becomes `0`.

4. **Compare the results:**
   - If `x == reversed`, return `true`.
   - Otherwise, return `false`.

We use `long` for the reversed number to prevent integer overflow when reversing a 32-bit integer.

## Complexity

Let `n` be the number of digits in `x`.

- **Time complexity: $$O(n)$$**

  Each iteration extracts and processes one digit.

  Therefore, the overall time complexity is O(n).

- **Space complexity: $$O(1)$$**

  We only use two additional variables, `temp` and `reversed`, regardless of the number of digits.

  Therefore, the overall space complexity is O(1).

## Code

```csharp
public class Solution
{
    public bool IsPalindrome(int x)
    {
        if (x < 0)
            return false;

        int temp = x;
        long reversed = 0;

        while (temp > 0)
        {
            reversed = reversed * 10 + temp % 10;
            temp /= 10;
        }

        return x == reversed;
    }
}
```
