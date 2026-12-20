# Python Task Manager

A simple command-line Task Manager application developed using Python. This project allows users to manage their daily tasks through a terminal interface.

Users can add, view, complete, and delete tasks. The application also implements file handling to store task information so that data remains available when the program is restarted.

## Features

- **Add Task** – Create a new task with a unique ID.
- **View Tasks** – Display all tasks and their current status.
- **Mark Task as Complete** – Change a task's status from `incomplete` to `complete`.
- **Delete Task** – Remove a task using its ID.
- **Save Tasks** – Store task information in a text file (`tasks.txt`).
- **Load Tasks** – Automatically load previously saved tasks when the application starts.

## Technologies & Concepts

- Python 3
- OS Module
- File Handling
- Dictionary Data Structure
- Functions
- Loops and Conditional Statements
- CRUD Operations

## Project Structure

```text
Basic Python/
│
├── Readme.md
├── Task_manager.py
└── tasks.txt
```

### File Description

| File              | Description                                                   |
| ----------------- | ------------------------------------------------------------- |
| `Task_manager.py` | Main Python program containing task management functionality. |
| `tasks.txt`       | Stores task data, including task ID, title, and status.       |
| `Readme.md`       | Project documentation.                                        |

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/wirdana-B/AI_Engineer.git
```

### 2. Navigate to the Project Folder

```bash
cd AI_Engineer
cd "Basic Python"
```

### 3. Run the Python Program

```bash
python Task_manager.py
```

## Application Menu

The application provides the following command-line menu:

```text
Task Manager Menu

1. Add Task
2. View Task
3. Mark task as complete
4. Delete Task
5. Exit

Enter your choice:
```

## Example Usage

### 1. Add Task

```text
Enter your choice: 1
Enter task title: Learn Python

Task 'Learn Python' added.
```

### 2. View Tasks

```text
Enter your choice: 2

[1] Learn Python - incomplete
[2] Build a Python Project - incomplete
```

### 3. Mark Task as Complete

```text
Enter your choice: 3
Enter task id to mark as complete: 1

Task 'Learn Python' marked as complete
```

### 4. Delete Task

```text
Enter your choice: 4
Enter task ID to delete: 2

Task deleted successfully.
```

## Data Storage

Task information is stored in `tasks.txt` using a simple text-based format.

Example:

```text
1 | Learn Python | complete
2 | Build a Python Project | incomplete
```

The program uses Python file handling to:

- Read existing task data when the application starts.
- Write updated task data when the user exits the application.

## Learning Objectives

This project was developed to practice fundamental Python programming concepts, including:

1. Understanding functions and modular programming.
2. Managing data using Python dictionaries.
3. Implementing CRUD (Create, Read, Update, Delete) operations.
4. Reading and writing data using text files.
5. Working with loops and conditional statements.
6. Using the OS module to check file existence.
7. Building a simple command-line application.

## Future Improvements

- Add task editing functionality.
- Implement input validation and error handling.
- Add task priorities (Low, Medium, High).
- Add task deadlines.
- Implement JSON or SQLite for data storage.
- Develop a graphical user interface (GUI).

---

**Author:** Wirdana

**Programming Language:** Python

**Project Category:** Basic Python / Python Fundamentals
