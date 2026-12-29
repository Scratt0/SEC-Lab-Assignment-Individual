# Lab 2: Software Engineering Tools and SDLC

## 1. UML Diagrams

Three UML diagrams were created for the required systems.

### Use Case Diagram: Library Management System

Actors:
- Librarian
- Member

Use cases:
- Borrow Book
- Return Book
- Search Catalog
- Add Book

File: `diagrams/use-case-diagram.md`

### Class Diagram: To-Do List Application

**Task class:**
- id
- description
- isCompleted
- markComplete()

**User class:**
- id
- name
- email
- addTask()
- removeTask()

A User manages multiple Tasks.

File: `diagrams/class-diagram.md`

### Activity Diagram: User Login

The login process:
1. Enter username and password.
2. Validate credentials.
3. If valid, access the dashboard.
4. If invalid, display an error message and allow another attempt.

File: `diagrams/activity-diagram.md`

## 2. Code Editors and Linters

A code editor is software used to write and edit source code. Examples include Visual Studio Code, Sublime Text, and Vim.

A linter analyzes source code and identifies problems such as style violations and potential programming errors.

Examples:
- ESLint: JavaScript
- Pylint: Python
- Checkstyle: Java

## 3. ESLint Practical Exercise

ESLint was installed using:

`npm install --save-dev eslint@9`

A JavaScript file named `example.js` was created with formatting problems.

Running `npx eslint example.js` identified seven errors, including:
- Missing spaces after commas.
- Incorrect spacing before function parentheses.
- Missing semicolons.

The following command automatically corrected the fixable errors:

`npx eslint example.js --fix`

Running ESLint again produced no errors.

The program was tested using `node example.js`.

Output:

```text
Hello Student
15
```
