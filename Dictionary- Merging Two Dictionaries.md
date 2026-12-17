## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge(dict1, dict2):
    merged_dict = {**dict1, **dict2}
    return merged_dict


dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"b": 20, "d": 4}

result = merge(dict1, dict2)
print("Merged Dictionary:", result)
```

## Output
```
Merged Dictionary: {'a': 1, 'b': 20, 'c': 3, 'd': 4}
```
## Result
The Python program successfully merges dict1 and dict2 using the merge() function and the ** unpacking operator, overwriting duplicate key values ('b') from dict1 with those from dict2.
