# 🧮 Python Calculator

> A command-line calculator built with Python.

## 📌 About The Project

This project is an interactive calculator that runs in the terminal. It allows the user to perform basic arithmetic operations and continue calculating using the previous result, without restarting the program.

🔗 Live Demo: https://appbrewery.github.io/python-day10-demo/

## ✨ Features

- ➕ Addition
- ➖ Subtraction
- ✖️ Multiplication
- ➗ Division
- 🔄 Continue calculating with the previous result
- 🆕 Start a brand new calculation at any time
- 🎨 ASCII art logo for a clean terminal interface

## 🧠 Concepts Practiced

- Functions with inputs and return values
- Docstrings
- Dictionaries
- Storing functions as values in a dictionary
- while loops
- Recursion
- User input handling

## 💡 How It Works

Instead of using a long chain of if / elif statements, each operation is stored in a dictionary that maps the operator symbol to its function:

operations = {
    "+": add,
    "-": subtract,
    "*": multiply,
    "/": divide,
}
Then the correct function is called dynamically based on the user's choice:

calculation_function = operations[operation_symbol]
answer = calculation_function(first_number, second_number)
## ▶️project link
https://appbrewery.github.io/python-day10-demo/

1. Clone the repository:
`bash
git clone https://github
