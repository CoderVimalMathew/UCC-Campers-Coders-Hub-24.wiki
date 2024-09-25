# Pylint
Prepared by
Vimal Mathew
## What is a linter?

A linter is a tool that analyzes source code to:
* Detect syntax errors.
* Find potential bugs.
* Enforce coding standards.

## What is Pylint?

* Pylint is a linter specifically designed for Python.
* In addition to general error checking, it ensures your Python code follows the PEP8 coding standards.
![How Pylint works](https://github.com/CoderVimalMathew/coolcodes/blob/main/images/Screenshot%20from%202024-09-25%2021-24-24.png)

## Websites..
* Python package index:  https://pypi.org/project/pylint/
* Documentation: https://pylint.readthedocs.io/en/stable/

Installing Pylint
Pylint can be installed using the Python package manager, pip:
Command: pip install pylint




To run Pylint on a source code:
Command: pylint filename.py
Pylint follows PEP8
1. Naming Conventions:
Classes: Use PascalCase 
Functions/Variables: Use snake_case 
2. Docstrings:
Add docstrings for modules, classes, and functions to describe their purpose.
3. Spacing:
Use 4 spaces per indentation level, not tabs.
Include spaces around operators and after commas.
4. Line Length:
Limit all lines to a maximum of 79 characters.
5. Imports:
Place all imports at the top of the file, with one per line.
6. String Formatting:
Use f-strings or format() for string interpolation.

Demo Program
Pylint Output
Pylint Message structure

File name   Line no.  Column no.


                              Error Codes     Error description             Error type
Pylint Error Codes
The first character represents the category of the issue
Major Categories
C: Convention (style and PEP 8 issues).
R: Refactor (code structure improvements).
W: Warning (potential problems).
E: Error (actual bugs or code issues).
F: Fatal (critical issues that prevent further analysis).
I: Information (Informational messages).

Pylint Error Codes
The second character onwards represents the specific error.
Complete list: Messages overview - Pylint 3.2.7 documentation 
Some examples:
0303 - Trailing whitespace
0311 - Bad Indentation
0243 - Invalid class object
               0001 - Syntax error
               0106 - Expression not assigned
0402 - Consider using from import
Fixing our program..







In line 4 column 13, we have unwanted white spaces.
Removing those among many other lines….
After fixing whitespaces..

Bad Indentation




Pylint prefers using 4 spaces per indentation, not tabs. 
With tab, even though perfectly aligned, it's actually 5 spaces instead of 8.
Replacing tabs with spaces

Docstrings
Docstrings are multi-line comments used to document Python modules, classes, methods, and functions.
They describe what the code does, making it easier to understand and maintain.
Pylint flags missing docstrings in:
Modules
Classes
Functions
So we have to add comments on our program.
Program with docstrings

Naming styles
1. snake_case
Used for: Variables, functions, and methods.
2. camelCase
Rarely used in Python, but sometimes for: Internal variables.
3. PascalCase
Used for: Class names.
4. UPPER_CASE
Used for: Constants.
Fixing naming styles...







person changed to Person (CamelCase).
Age changed to age (snake_case).
Printinfo changed to print_info (snake_case).
Pylint output



Finally, Standard modules should be placed before third party modules.
Disabling Pylint
For many subjective reasons, we might choose to bypass pylint suggestions.
Syntax: #pylint: disable=’error_type’ 

String formatting
Additionally it’s preferred to use f-strings or format() according to PEP8.

Final pylint output
Conclusion
Overall, Pylint is a essential tool that helps to maintain high coding standards by enforcing PEP8 guidelines and detecting potential issues early.
It promotes clean and readable code through checks for naming conventions, proper indentation, and docstring usage.
By identifying bugs and suggesting refactoring opportunities, Pylint enhances the efficiency and maintainability of Python code.
Programmers can disable specific warnings, allowing flexibility in code checks based on project needs.


Thank You
