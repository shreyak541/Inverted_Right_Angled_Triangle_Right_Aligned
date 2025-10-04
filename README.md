# Inverted Right-Angled Triangle (Right-Aligned)

This Python script prints an **inverted right-aligned right-angled triangle** using asterisks (`*`).

---

## What Is an Inverted Right-Aligned Triangle?

An **inverted right-aligned triangle** is a pattern where the right angle is at the **top-right corner**, and the number of stars decreases in each row from top to bottom. Each row is padded with leading spaces to align the stars to the right.

---

## How It Works

1. Prompts the user to enter the number of rows (`n`).
2. Uses a `for` loop to iterate from `n` down to `1`.
3. In each iteration, prints leading spaces followed by asterisks (`*`) to create right alignment.
   - Leading spaces: `n - i` (increases as row number decreases)
   - Asterisks: `i` (decreases as row number decreases)

**Core Logic:**
```python
for i in range(n, 0, -1):
    print(" " * (n - i) + "*" * i)
```

## Features

- Simple and beginner-friendly.

- Demonstrates reverse looping in Python.

- Useful for pattern-based programming practice and DSA preparation.

## How to Run

Save the file as inverted_right_triangle.py and run it:

```bash
python inverted_right_triangle.py
```
