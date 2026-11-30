# Python Strings & Type Conversion

---

## 1. String Indexing

**Definition:**
String Indexing means accessing a specific character from a string using its position (index). In Python, the index always starts from **0**.

> **Analogy:** Think of a string like a train. The first bogie is number 0, the second is number 1, and so on.

**Syntax:** `string_name[index_number]`

**Example:**
~~~python
name = "Python"
# Index:  012345
~~~

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Character** | P | y | t | h | o | n |

~~~python
print(name[0])  # Output: P
print(name[3])  # Output: h
~~~

**Negative Indexing (Tricky Part):**
Python also allows negative indexing, which starts from the **end** of the string.
~~~python
print(name[-1]) # Output: n (Last character)
print(name[-2]) # Output: o (Second last character)
~~~

---

## 2. String Slicing

**Definition:**
String Slicing is a way to extract a specific **part (substring)** from a string.

> **Analogy:** Think of slicing a cake. You don't take the whole cake, you take a specific piece from it.

**Syntax:** `string_name[start : stop : step]`
*   **start:** Where to begin (included).
*   **stop:** Where to end (excluded - it stops before this index).
*   **step:** How many characters to jump (optional).

**Example:**
~~~python
text = "Programming"
# Index:  012345678910
~~~

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Character** | P | r | o | g | r | a | m | m | i | n | g |

~~~python
print(text[0:4])  # Output: Prog (Starts at 0, stops before 4)
print(text[3:7])  # Output: gram (Starts at 3, stops before 7)
print(text[:5])   # Output: Progr (If start is empty, it starts from 0)
print(text[5:])   # Output: amming (If stop is empty, it goes to the end)
~~~

---

## 3. Type Conversion

**Definition:**
Sometimes we need to change one data type to another (e.g., Integer to String). This process is called Type Conversion. Python has two ways to do this.

### A. Explicit Type Conversion (Type Casting)
**Definition:**
When **you (the programmer)** manually change the data type using built-in functions like `int()`, `float()`, or `str()`.


### Common Explicit Conversion Functions

| Function | Description | Syntax | Example |
| :--- | :--- | :--- | :--- |
| **`int()`** | Converts to Integer | `int(value)` | `int("10")` → `10` |
| **`float()`** | Converts to Float | `float(value)` | `float("3.14")` → `3.14` |
| **`str()`** | Converts to String | `str(value)` | `str(25)` → `"25"` |
| **`bool()`** | Converts to Boolean | `bool(value)` | `bool(1)` → `True` |
> **Common Mistake:** You cannot convert a word into a number. `int("hello")` will give an **Error**.

---

### B. Implicit Type Conversion (Type Coercion)
**Definition:**
When **Python automatically** changes one data type to another by itself. You don't need to write any special function.

> **Analogy:** When you mix water and juice, it automatically becomes a new mixed drink. You don't need a machine.

**Easy Examples:**
~~~python
# Integer and Division (Implicit Float Conversion)
num = 12
print(num)             # Output: 12
print(type(num))       # Output: <class 'int'>

divide = num / 2       # Division (/) always returns a Float in Python
print(divide)          # Output: 6.0
print(type(divide))    # Output: <class 'float'> (Auto converted from int)
~~~

---

## Quick Summary Table

| Feature | Explicit Conversion | Implicit Conversion |
| :--- | :--- | :--- |
| **Who does it?** | Programmer (Manually) | Python (Automatically) |
| **How to do it?** | Using functions like `int()`, `str()` | Just do normal math like `+`, `-` |
| **Example** | `str(50)` | `10 + 5.5` |
| **Risk** | Might throw an Error | No data loss, very safe |