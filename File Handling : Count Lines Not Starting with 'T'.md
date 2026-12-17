# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
# Open story.txt in read mode
with open("story.txt", "r") as file:
    # Initialize counter to zero
    count = 0

    # Iterate through each line of the file
    for line in file:
        # Check if the line is non-empty and its first character is not 'T'
        if line and line[0] != "T":
            count += 1

# Print the count of lines not starting with 'T'
print("Number of lines not starting with 'T':", count)
```

## Output
```
Number of lines not starting with 'T': 2
```
## Result
The Python program successfully reads story.txt line by line and counts the lines that do not start with the character 'T'.
