# Input Function and Formatted String

---

## Python `input()` Function

### **Definition :**
#### *The `input()` function is used to collect information from the user (such as their name, age, or a number). It pauses the program and waits for the user to type something, then returns the entered value as a **String (`str`)**.*

---

### **How It Works (Point by Point)**
1. **Pauses the Program:** The program stops running and waits for user interaction.
2. **Shows a Prompt:** It displays a message (like "Enter your name:") to guide the user on what to type.
3. **Collects Data:** The user types their answer and presses Enter.
4. **Returns a String:** Whatever the user types is always saved as **text (String)**, even if they type numbers.

---
> ####  The Golden Rule: `input()` ALWAYS Returns a String
> 
> No matter what the user types—even if they type a pure number like `25` or `3.14`—Python will always save it as **Text (String)**. 
> 
> If you want to do math with the input, you **must** convert it using `int()` or `float()`.

---

### **Examples & Outputs**

**Example 1: Basic Text Input**
```python
# Asking for the user's name
name = input("What is your name? ")
print("Hello,", name)
```

---

## Python Formatted Strings (f-strings)

### **Definition :**
#### *Formatted Strings are a simple way to put variables directly inside a sentence using placeholders. It uses an `f` before the quotes and places variables inside curly braces `{}`.*

### **Syntax**
```python
f"Text here {variable_name}"
```
### **Examples & Outputs**
```python 
name = "Tahmid"
age = 18

# Embedding variables and expressions
print(f"Hello, {name}! Next year you will be {age + 1}.")
# Output: Hello, Tahmid! Next year you will be 19.

```
