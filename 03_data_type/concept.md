# What is a Data Type?

A **Data Type** tells Python what kind of value a variable is holding. 

Just like we classify real-world items into numbers or words, Python classifies data so it knows **what operations it can perform** on that data.

---

## Simple Real-World Analogy
Think of Data Types like containers in a kitchen:
- You store **water** in a bottle.
- You store **sugar** in a jar.
- You store **fruit** in a basket.

Similarly, Python uses different "containers" or **Data Types** for different types of information:

| Data Type | What it Represents | Real-Life Example |
| :--- | :--- | :--- |
| **String (`str`)** | Text inside quotes | Your name (`"Rahat"`) |
| **Integer (`int`)** | Whole numbers | Your age (`20`) |
| **Float (`float`)** | Decimal numbers | Item price (`99.50`) |
| **Boolean (`bool`)** | True or False state | Is light ON? (`True`) |

---

# Python Fundamental Data Types

In Python, every value has a data type. The 4 most basic data types are:

## 1. String (`str`)
Text enclosed inside single quotes (`'...'`) or double quotes (`"..."`).
- **Examples:** `name = "Rahat"`, `city = 'Dhaka'`
- ⚠️ **Tricky Rule:** Anything inside quotes becomes a String!
  - `x = "100"`  ➡️ This is a **String**, NOT an Integer!

## 2. Integer (`int`)
Whole numbers without decimals (positive, negative, or zero).
- **Examples:** `age = 20`, `temperature = -5`, `items = 0`

## 3. Float (`float`)
Numbers that contain a decimal point (`.`).
- **Examples:** `price = 99.99`, `gpa = 3.8`, `weight = 65.0`

## 4. Boolean (`bool`)
Represents conditional truth values: either `True` or `False`.
- **Examples:** `is_passed = True`, `is_raining = False`
- ⚠️ **Syntax Rule:** `True` and `False` MUST start with a **Capital Letter** (Python is case-sensitive).

---

## How to Check Data Type?
Use Python's built-in `type()` function to check the data type of any variable.

```python
age = 20
print(type(age))  # Output: <class 'int'>

price = 99.99
print(type(price))  # Output: <class 'float'>

name = "Rahat"
print(type(name))  # Output: <class 'str'>

is_active = True
print(type(is_active))  # Output: <class 'bool'>