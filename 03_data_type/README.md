# 🐍 Day 3: Python Fundamental Data Types

Welcome to Day 3 of the **Python by Problem Solving** series! 🚀  
In this lesson, we explore how Python classifies different kinds of information in memory using **Data Types** and how to verify them in code.

---

## 📚 Core Concepts

### What is a Data Type?
A Data Type tells Python what kind of value a variable is holding so it knows what operations can be performed on it.

Think of Data Types like kitchen containers:
- 🥤 **Water** goes in a bottle ➡️ `str` (Text)
- 🫙 **Sugar** goes in a jar ➡️ `int` (Whole Number)
- 🧃 **Juice** goes in a glass ➡️ `float` (Decimal Number)

---

### The 4 Basic Data Types

| Type | Name | Description | Example |
| :--- | :--- | :--- | :--- |
| `str` | String | Plain text inside single or double quotes | `"Rahat"`, `'Dhaka'` |
| `int` | Integer | Positive or negative whole numbers | `20`, `-5` |
| `float` | Float | Numbers with a decimal point | `99.99`, `100.0` |
| `bool` | Boolean | Conditional truth state (`True` or `False`) | `True`, `False` |

---

## ⚡ Key Rules & Syntax

```python
# 1. Quotes turn anything into a String!
x = "100"  # This is a String, NOT an Integer!

# 2. Booleans MUST start with a Capital Letter!
is_passed = True  # 'true' with a lowercase 't' will cause a NameError

# 3. Checking Data Types using type()
age = 20
print(type(age))  # Output: <class 'int'>