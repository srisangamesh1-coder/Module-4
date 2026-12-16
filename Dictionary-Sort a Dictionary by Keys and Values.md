# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```

dict1 = {'c': 30, 'a': 10, 'b': 20, 'd': 40}

print("Original Dictionary:", dict1)

sorted_keys = dict(sorted(dict1.items()))
print("Dictionary sorted by keys:", sorted_keys)

sorted_values = dict(sorted(dict1.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sorted_values)
```
## Sample Output
```
Original Dictionary: {'c': 30, 'a': 10, 'b': 20, 'd': 40}
Dictionary sorted by keys: {'a': 10, 'b': 20, 'c': 30, 'd': 40}
Dictionary sorted by values: {'c': 30, 'a': 10, 'b': 20, 'd': 40}
```
## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
