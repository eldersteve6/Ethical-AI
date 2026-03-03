Write pseudocode for a function that checks if a string is a palindrome.

FUNCTION is_palindrome(string):

Normalizes the string
Remove spaces and punctuation
Initialize two pointers: left = 0, right = length - 1
WHILE left < right: IF character at left != character at right: RETURN False Increment left, decrement right 5. RETURN True

## Implement your solution in Python.

 def is_palindrome(s): 
 
 """ Check if a string is a palindrome. Ignores spaces, and punctuation.""" 
 #### Normalize string: remove spaces and punctuation 
 s = ''.join( char for char in s if char.isalnum() )

 # Initialize pointers
 left = 0
 right = len(s) - 1

 # Compare characters from both ends
 while left < right:
     if s[left] != s[right]:            
        return False
    left += 1
    right -= 1

 return True

 Test

 examples = ["racecar", "hello", "ma, dam", "A man a plan a canal Panama"]

 for word in examples: result = is_palindrome(word)
   print(f"'{word}' = {result}")
   

## What did you learn from solving it before asking AI?

 I learned about;

 1. How loops work

 2. The meaning of palindrome

# Reflection

## How is your understanding different now?

 My understanding is now much better as I have gained deeper understanding and seen different approaches to implement it.

## Could you now write similar function (e.g reverse a string) without help?

 Yes



