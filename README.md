



🐍 Python Inputs Tutorial — Learn User Input in Python



A beginner-friendly guide to understanding the input() function in Python, including type conversion, multiple inputs, and input validation with real-world examples and exercises.


📚 Overview

This repository helps you master Python’s user input system — from taking simple input to validating complex data.

The tutorials are organized in easy-to-follow Jupyter Notebooks, so you can run, modify, and experiment with each example interactively.




🧩 Topics Covered
Section	Description
🟢 Basic Input	Learn how input() works and how to store user data
🔢 Type Conversion	Convert strings to integers or floats using int() and float()
🧠 Multiple Inputs	Take multiple values in one line using split() and map()
🛡️ Input Validation	Handle errors and validate input using try–except
🧮 Practice Exercises	Apply your learning through examples and challenges
📋 Summary Table	Quick revision of syntax and concepts



🧠 What You’ll Learn

How input() pauses a program and waits for user input

Why every input is a string by default

How to convert user input to numbers

Using split() for multiple values in one line

Writing error-free programs with validation (try–except)

Real-life examples like name prompts, age calculations, and marks validation



⚙️ File Structure
python-inputs-tutorial/
│
├── 01_basic_input.ipynb
├── 02_type_conversion.ipynb
├── 03_multiple_inputs.ipynb
├── 04_input_validation.ipynb
├── 05_practice_exercises.ipynb
├── 06_summary.ipynb
└── README.md

🚀 Getting Started
1️⃣ Clone the Repository
git clone https://github.com/<datascikhan>/python-inputs-tutorial.git
cd python-inputs-tutorial

2️⃣ Open in Jupyter Notebook

If Jupyter is installed:

jupyter notebook


Then open any .ipynb file and start coding interactively.

🧰 Requirements

Python 3.x

Jupyter Notebook (install with pip install notebook)

Optional tools:

VS Code or JupyterLab

Git for version control

📘 Example Snippets
Basic Input Example
name = input("Apna naam likhiye: ")
print("Assalam-o-Alaikum,", name)

Type Conversion Example
num1 = int(input("Pehla number likhiye: "))
num2 = int(input("Doosra number likhiye: "))
print("Dono numbers ka sum hai:", num1 + num2)

Multiple Inputs Example
a, b = map(int, input("Do numbers likhiye (space ke sath): ").split())
print("Sum hai:", a + b)

Input Validation Example
while True:
    try:
        age = int(input("Enter your age: "))
        break
    except ValueError:
        print("Please enter a valid number.")

🏁 Summary Table
Purpose	Example	Notes
Basic input	name = input("Enter name: ")	Returns string
Integer input	num = int(input("Enter number: "))	Use int()
Float input	price = float(input("Enter price: "))	Use float()
Multiple inputs	a, b = input().split()	Splits by spaces
Validation	Use try...except	Handles bad inputs
💡 Keywords (SEO)

python input tutorial, python input examples, python type conversion, python split input, python input validation, learn python basics, python for beginners, interactive python notebook, jupyter python learning

✨ Author

Created by: [datascikhan]
📧 Contact: [datascikhan.email@example.com
]
🌐 GitHub: https://github.com/datascikhan

📄 License

This project is licensed under the MIT License — you can freely use, modify, and share it for educational purposes.

⭐ If this repository helped you, give it a star on GitHub and share it with other Python learners!
