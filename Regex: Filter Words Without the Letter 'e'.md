# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

l1 = []

for i in items:

    if not re.search(r"e", i):
    
        l1.append(i)

print("Words without letter 'e':", l1)

## Output
<img width="497" height="117" alt="Screenshot 2026-12-19 215520" src="https://github.com/user-attachments/assets/5bad014f-a42a-4637-9543-e3e4d51b4a58" />

## Result
Thus, the Python program to filter words without the letter 'e' using regular expressions was executed successfully and the output was verified.
