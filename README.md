# Module 3 - Python Programs

This README brings together five programs on lists, regular expressions, strings, and tuples.

## Contents

1. [Sum of List Items](#1-sum-of-list-items)
2. [Filter Words Without the Letter `e`](#2-filter-words-without-the-letter-e)
3. [Remove a Character at an Index](#3-remove-a-character-at-an-index)
4. [String Palindrome Check](#4-string-palindrome-check)
5. [Check Element Existence in a Tuple](#5-check-element-existence-in-a-tuple)

---

## 1. Sum of List Items

### Aim

To calculate the sum of all elements in a list.

### Procedure

1. Define a list of numbers.
2. Use Python's `sum()` function to calculate the total.
3. Print the total.

### Program

```python
numbers = [1, 2, 3, 4, 5]
total = sum(numbers)
print(total)
```

### Output

```text
15
```

### Result

The program executes successfully and produces the expected output.

---

## 2. Filter Words Without the Letter `e`

### Aim

To use a regular expression to select words that do not contain the letter `e`.

### Procedure

1. Import the `re` module and define the list of words.
2. Check each word for the letter `e`.
3. Add words without `e` to a new list.
4. Print the filtered list.

### Program

```python
import re

items = ["goal", "new", "user", "sit", "eat", "dinner"]
filtered = []

for word in items:
    if not re.search(r"e", word):
        filtered.append(word)

print(filtered)
```

### Output

```text
['goal', 'sit']
```

### Result

The program executes successfully and produces the expected output.

---

## 3. Remove a Character at an Index

### Aim

To accept a string and remove the character at a specified index.

### Procedure

1. Define a function that accepts a string and an index.
2. Build a new string from every character except the one at that index.
3. Read the string and index from the user.
4. Print the modified string.

### Program

```python
def remove(text, n):
    result = ""
    for index in range(len(text)):
        if index != n:
            result += text[index]
    return result


text = input()
n = int(input())
print(remove(text, n))
```

### Output

```text
Input:
Python
2

Output:
Pyhon
```

### Result

The program executes successfully and produces the expected output.

---

## 4. String Palindrome Check

### Aim

To check whether the string `"google"` is a palindrome.

### Procedure

1. Assign `"google"` to a variable.
2. Reverse the string using slicing.
3. Compare the original string with its reverse.
4. Print whether the string is a palindrome.

### Program

```python
text = "google"
reversed_text = text[::-1]

if text == reversed_text:
    print("Palindrome")
else:
    print("Not a palindrome")
```

### Output

```text
Not a palindrome
```

### Result

The program executes successfully and produces the expected output.

---

## 5. Check Element Existence in a Tuple

### Aim

To check whether the elements `'n'` and `8` exist in a tuple.

### Procedure

1. Define a tuple containing strings and numbers.
2. Use the `in` operator to check for `'n'` and `8`.
3. Print both results.

### Program

```python
values = (1, "n", 4, 8, "python")

print("Is 'n' present?", "n" in values)
print("Is 8 present?", 8 in values)
```

### Output

```text
Is 'n' present? True
Is 8 present? True
```

### Result

The program executes successfully and produces the expected output.
