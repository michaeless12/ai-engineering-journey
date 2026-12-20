# AI Engineering Journey Log

## Dec 3, 2026 (catch-up entry)
Hours: [about 60 total since October]

**Did**
- Built and deployed Ada, an AI ordering assistant for a Lagos restaurant (Python, Streamlit, Groq API).
- Added day-based menus, delivery zones, nutrition tags, closing hours, brand colors and a WhatsApp order button.
- Order totals are calculated in Python through tool calling, not by the model.
- Finished the Week 4 class assignments (RAG pipeline and a Streamlit app) myself.
- Wrote the README with a test table, and checked my GitHub Wrapped (28 commits, 10 active days).
- Started planning toward an AI engineering job or freelance work by April.

**Learned 
- Cosine similarity compares the direction of two lists of numbers, so similar meanings score high.
- When a RAG answer is wrong, check the retrieved chunks first. If the right chunk isn't there, no prompt will fix it.
- Streamlit reruns the whole script on every click, so session state stops it from re-embedding the document.
- The model shouldn't do math. Python does the calculation and the model only reports it.
- Pushing to GitHub is not the same as the live app updating. It needs a redeploy or a reboot.

**Broke / fixed**
- The live app was running old code, so it missed the menu question and accepted a soup on the wrong day. Fixed by committing again and rebooting the app.
- A tester found my debug panel showing raw data. Removed it from `app.py`.
- Ada offered orders for tomorrow when closed. Added a rule against it.
- My theme file was named `config.toml.` with an extra dot, so it didn't load. Fixed the name.

**Honest note:** I built this with AI guidance. I understand how it works in practice, but I can't yet explain the theory. CS50P and writing tests are how I fix that.

**Tomorrow**
- CS50P Lecture 0
- Replace placeholder prices and calories in Ada
- Run the test table on the live app
## Dec 4, 2026
Hours: [2] (CS50P only)

**Did**
- Started CS50P Lecture 0, first 12 minutes: https://cs50.harvard.edu/python
- Learned what a CLI (command-line interface) is.

**Learned (in my own words)**
- Python is the language. The Python interpreter is the program that reads my code and runs it. VS Code is only the editor where I write it.
- A function is an action Python already knows how to do, like print.
- An argument is the input I give a function, like the text inside print("hello").
- A side effect is something a function does besides returning a value. print shows text on the screen, which is a side effect.
- A bug is a mistake in code. Debugging is finding and fixing it.
- A CLI is a text window where I type commands to control the computer. The terminal in VS Code is the same thing.

**Broke / fixed**
- I thought VS Code interprets the code. It doesn't. The Python interpreter runs it, and VS Code is the editor.
- I mixed up "code cell" (a Jupyter notebook term) with VS Code.
- Some of the first part was review from my class, so I'm testing myself with Problem Set 0 instead of watching everything.

**Tomorrow**
- Finish Lecture 0 and do the 5-minute self-test.
- Start Problem Set 0.
- After 9am: replace Ada's placeholder prices and calories, and run the README test table.
## Dec 5,2026
Hours:[0.5]

**Did**
- CS50P Lecture 0, first 30 minutes done (up to named parameters)
 **Learned**
 - Bugs are mistakes in code. Finding and fixing them is debugging
 - A return value is what a function hands back to the code that called it. input() returns what the user typed
 - A variable is a name that stores a value, like name = input("What's your name)
 - Comments start with # and explain what the code does. Python ignores them, and I use them as a to-do-list

 - **Tomorrow**
 - Finish the rest of lecture 0 first, then the 5-minute self test, then Problem Set 0
 - ## Dec 6, 2026
Hours: [1] (CS50P, from the written notes)

**Did**
- Read the Lecture 0 notes on variables: https://cs50.harvard.edu/python/notes/0
- Wrote my first program with input, a variable and print, and ran it from the VS Code terminal with python hello.py.
- Fixed a TypeError in a class notebook: 'list' object is not callable.

**Learned (in my own words)**
- A variable is a labeled box. name = input("...") stores what the user types in the box called name.
- Quotes mean plain text, and no quotes means look inside the box. print("name") prints the word name, and print(name) prints what's stored in it.
- To run a file I type python hello.py. Typing hello.py alone gives an error.
- The error 'list' object is not callable means I used a list like a function. I read the last line of the error first, then the arrow that shows where it broke.

**Broke / fixed**
- I typed hello.py without python in front of it, and PowerShell didn't recognise it.
- When the program asked for my name, I typed python hello.py, so it printed that back. The variable stores whatever the user types.

**Tomorrow**
- Keep reading the Lecture 0 notes from where the Variables section ends.
- Do Problem Set 0.
- After 9am: Ada's real prices and the README test table.

- ## Dec 7, 2026
Hours: [0.5] (CS50P notes)
- Read more of the Lecture 0 notes on variables.

- ## Dec 8-9, 2026
Hours: 0. Power and internet problems.

## Dec 10, 2026
Hours: 1 (CS50P, Lecture 0 notes)

**Did**
- Continued reading the CS50P Lecture 0 notes on variables and functions.
- Practised using `input()` to collect user input and store it in variables.
- Explored different ways of using `print()` with string concatenation (`+`) and multiple arguments (`, `).
- Learned how to control line breaks using the `end` parameter in `print()`.

**Learned (in my own words)**
- A string (`str`) is a sequence of text characters.
- Functions can accept arguments that influence how they behave.
- Using `+` joins strings together before printing, while commas pass separate arguments to `print()`.
- `print()` uses a space as the default separator between multiple arguments.
- By default, `print()` ends with `\n`, which creates a new line.
- The `end` parameter allows me to change what happens after printing. For example, `end=""` prevents an automatic line break.
- A parameter is a variable defined by a function, while an argument is the actual value passed to it.
- Comments begin with `#` and are ignored by Python when executing code.

**Broke / fixed**
- Initially struggled to understand the difference between using `+` and commas in `print()`. Resolved this by comparing how both approaches work internally.
- Noticed a small inconsistency in the Harvard notes: `print("hello,", end="")` produces `hello,David`, not `hello, David`. A space must be included explicitly.

**Tomorrow**
- Continue reading the CS50P Lecture 0 notes.
- Practise using `print()` with different arguments and separators.
- Continue working towards Problem Set 0.

- ## Dec 11, 2026
Hours: [1] (CS50P, Lecture 0 notes; written the next day)

**Did**
- Continued reading the CS50P Lecture 0 notes on strings and quotation marks.
- Practised identifying valid and invalid ways of writing strings containing quotation marks.
- Explored how Python handles single and double quotation marks inside strings.
- Worked through examples involving escape characters.

**Learned (in my own words)**
- A string (`str`) is a sequence of text characters.
- Python allows both single (`' '`) and double (`" "`) quotation marks to define strings.
- Different types of quotation marks can coexist inside a string. For example, `"I'm learning Python"` works because the apostrophe doesn't interfere with the double quotation marks.
- Using the same type of quotation mark inside a string can cause a SyntaxError if Python mistakes it for the end of the string.
- Escape characters use a backslash (`\`) to change how Python interprets certain characters.
- `\"` allows me to include double quotation marks inside a double-quoted string.
- `\'` allows me to include single quotation marks inside a single-quoted string.
- `\\` represents a literal backslash inside a string.
- The choice of quotation marks and proper use of escape characters helps Python identify where strings begin and end.

**Broke / fixed**
- Initially struggled to understand why quotation marks inside strings cause SyntaxErrors.
- Clarified that Python interprets matching, unescaped quotation marks as the end of a string.
- Practised identifying when to switch quotation styles and when to use escape characters.

**Tomorrow**
- Continue reading the CS50P Lecture 0 notes.
- Practise writing strings containing quotation marks.
- Continue working towards Problem Set 0.

- ## Dec 12, 2026
Hours: [0.2] (CS50P notes, morning session)

**Did**
- Continued the Lecture 0 notes: f-strings and the "More on Strings" section.

**Learned (reword in my own words)**
- An f-string starts with `f` and lets me put a variable inside curly braces, like `print(f"hello, {name}")`.

  ## Dec 13, 2026
Hours: [1.5] (CS50P)

**Did**
- Compared `print("hello,", name, "!")` with `print(f"hello, {name}!")`.
- Wrote a program that cleans a name with `strip()` and `title()` and prints it with an f-string.
- Fixed a SyntaxError caused by a stray dot after `title()`.

**Learned (in my own words)**
- `print` with commas puts a space between every piece. An f-string prints exactly what I write, with the variable dropped into the curly braces.
- `strip()` only removes spaces at the start and end of the text it's attached to. I attach it to the variable, not to a finished sentence.
- Methods chain left to right with dots, like `name.strip().title()`, and there's no dot at the end.
- A terminal runs a whole `.py` file from top to bottom and starts fresh each time. A notebook cell runs one chunk and remembers variables between cells.
- To read an error, I check the last line for the type, then the line above for where it broke. The `^` marks the spot.

**Broke / fixed**
- A stray dot after `title()` caused a SyntaxError. I removed it.
- `strip()` did nothing when I attached it to the whole greeting, because the extra spaces weren't at its ends. I cleaned the name first and it worked.

**Tomorrow**
- Integers, floats and `round`, then defining my own functions with `def`, parameters and `return`.
- After 9am: 30 minutes on Ada, replacing the placeholder prices and running 4 or 5 rows of the test table

## Dec 14-17, 2026
Hours: 0. due to power and internet problems

## Dec 18, 2026
Hours: [1] (CS50P, Lecture 0)

**Did**
- Continued studying CS50P Lecture 0.
- Started learning about integers (`int`) and mathematical operators.
- Explored the modulo (`%`) operator.
- Created an interactive calculator using `input()`.
- Practised running Python programs from the terminal.

**Learned (in my own words)**
- Python uses `int` to represent integers.
- The modulo operator `%` gives the remainder after division.
- `input()` receives user input as a string, even when the input looks like a number.
- Started understanding how Python executes code and receives input through the terminal.

**Broke / fixed**
- Initially confused the code written in VS Code with the input expected in the terminal.
- Fixed the confusion and successfully ran my interactive calculator.

**Tomorrow**
- Continue CS50P Lecture 0.
- Study type conversion and floats.
- Practise the concepts covered so far.

## Dec 19, 2026
Hours: [1.2] (CS50P, Lecture 0; written the next day)

**Did**
- Continued Harvard CS50P Lecture 0.
- Worked through Readability Wins.
- Studied floats and how to handle decimal numbers.
- Practised rounding numbers with `round()`.
- Learned how to format numbers using f-strings, including thousands separators and decimal places.
- Started learning how to define and call functions using `def`.

**Learned (in my own words)**
- Meaningful variable names make code easier to understand. `first_number` is more descriptive than `x`.
- Floats allow Python to work with decimal numbers, unlike integers, which represent whole numbers.
- `round()` can round numerical values, while f-string formatting controls how numbers are displayed.
- `.2f` displays exactly two decimal places.
- Python functions allow us to create reusable blocks of code.
- Defining a function doesn't execute it. We have to call it.
- Parameters receive values inside a function, while arguments are the values passed when calling it.

**Broke / fixed**
- Initially misunderstood what happens when a function is defined but never called.
- Corrected my understanding of Python's execution order.
- Still need more practice with function parameters and default values.

**Tomorrow**
- Continue with default parameters.
- Learn about `main()` and return values.
- Complete Lecture 0.
- Practise the concepts covered so far.


