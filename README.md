# se-lab1-sarsalijo

## About me
- Name: John Miko Sarsalijo
- Section: BSCS-DS 3
- Course goal: I want to get comfortable working with Git branches in a team and catch my own bugs with tests before pushing code.

## Project idea
I want to build a simple deadline and lab tracker for college students who handle several coding subjects at once. It would send reminders before submissions close and group tasks by subject so nothing gets missed during busy weeks.

## Setup
```text
git version 2.53.0.windows.2
Python 3.14.6
1.147.0
```

## Reflection

1. **What did the AI get right, and what did it get wrong or leave out?**
It got the basic average formula right using `sum(grades) / len(grades)`, which worked fine for normal number lists. What it left out was handling an empty list, so passing `[]` caused a ZeroDivisionError crash.

2. **Why should you write tests before trusting AI-generated code?**
AI output usually looks clean even when it has edge-case bugs. Writing tests first forces me to check what the code actually needs to do, like returning 0 on an empty list, before using it anywhere else.

3. **Why does it matter that your commits show your real name and email?**
In a group project, the commit history is how everyone sees who worked on what part of the code. Linking my real name and GitHub email also makes sure my commits count on my profile and keeps things easy to trace if a change breaks something.
