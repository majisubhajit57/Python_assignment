# Python_assignment
I have written an answer for my data types.
# Assignment 2: Python Lists and Type Conversion

## Problem Statement
Write a Python program to:
- Create a list containing five subject names.
- Display the complete list.
- Display the number of subjects using `len()`.
- Display the data type of the list.
- Convert the string `"2026"` into an integer.
- Convert the integer `85` into a float.
- Display the converted values and their types.

---

## Python Code (`assignment2.py`)

```python
# Assignment 2: Python Lists and Type Conversion

# Create a list containing five subject names
subjects = ['Python', 'DBMS', 'Java', 'Networks', 'AI']

# Display the complete list
print("Subjects:", subjects)

# Display the number of subjects using len()
print("Number of subjects:", len(subjects))

# Display the data type of the list
print("Data type:", type(subjects))

# Convert the string "2026" into an integer
year_str = "2026"
converted_year = int(year_str)

# Convert the integer 85 into a float
mark_int = 85
converted_mark = float(mark_int)

# Display the converted values and their types
print("Converted year:", converted_year)
print("Type:", type(converted_year))
print("Converted mark:", converted_mark)
print("Type:", type(converted_mark))
```

---

## Output

```text
Subjects: ['Python', 'DBMS', 'Java', 'Networks', 'AI']
Number of subjects: 5
Data type: <class 'list'>
Converted year: 2026
Type: <class 'int'>
Converted mark: 85.0
Type: <class 'float'>
```

## Output Screenshot

![Assignment 2 Output](assignment2_output.png)

---

## How to Run

```bash
python assignment2.py
```
````[cite: 1, 2]
