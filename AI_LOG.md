# AI Usage Log

## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function average(grades) that returns the average of a list of numbers.
- What it gave me: A short function using `return sum(grades) / len(grades)`.
- What was wrong or missing: It did not check for an empty list, so `average([])` raised a ZeroDivisionError instead of returning 0.
- How I checked it: Ran `python -m pytest` on `test_grades.py` with the three lab tests and an extra test for decimal grades.
- What I changed: Added an `if not grades:` check at the top to return `0` when the list is empty.
