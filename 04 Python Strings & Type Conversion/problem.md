# Practice Problems

**1. Indexing & Length**
Given the string `word = "Python"`, write a code to print the first and the last character of the string using both positive and negative indexing.

**2. Slicing the Middle**
Given the string `text = "Programming"`, extract and print the word `"gram"` using string slicing. 

**3. Type Conversion**
You have a string variable: `price_str = "99.5"`. Convert this string into a float, add `0.5` to it, and print the final result.

**4. Implicit vs Explicit**
Look at this code:
```python
num1 = 10
num2 = "20"
result = num1 + int(num2)
print(result)
```
--- 

## Homework Problem

### Task Description
You have a raw string containing user details separated by a dash. Your task is to extract specific parts of this string using slicing and convert the extracted string into an integer.

### Requirements
1. Create a variable named `data = "Rahat-20-99.5"`.
2. Use **String Slicing** to extract only the name `"Rahat"` and print it.
3. Use **String Slicing** to extract only the age `"20"`, convert it to an integer using `int()`, and print the value along with its type.
4. Use **String Slicing** to extract the price `"99.5"`, convert it to a float using `float()`, and print the value along with its type.

### Expected Output Example
```text
Rahat
20 <class 'int'>
99.5 <class 'float'>