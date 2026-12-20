# Python Task Manager

A simple command-line Task Manager application built with Python. This project allows users to manage their daily tasks through a terminal interface, including adding, viewing, completing, and deleting tasks.

The application uses Python dictionaries to store task data and file handling to save tasks permanently in a text file.

## Features

- **Add Task** – Add a new task with a unique ID and title.
- **View Tasks** – Display all available tasks along with their current status.
- **Mark Task as Complete** – Update a task's status from `incomplete` to `complete`.
- **Delete Task** – Remove a task from the task list using its ID.
- **Data Persistence** – Automatically save tasks to a text file (`tasks.txt`) when exiting the application.
- **Load Saved Tasks** – Load previously saved tasks when the application starts.

## Technologies Used

- Python 3
- OS Module
- File Handling (`open()`, `read()`, `write()`)
- Dictionary Data Structure
- Loops and Conditional Statements
- Functions

## Project Structure

```text
Python-Task-Manager/
│
├── main.py
├── tasks.txt
└── README.md
```

**File descriptions:**
- `main.py` – Contains the main application and task management functions.
- `tasks.txt` – Stores task data for future use.
- `README.md` – Project documentation.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Python-Task-Manager.git
```

### 2. Navigate to the Project Directory

```bash
cd Python-Task-Manager
```

### 3. Run the Application

```bash
python main.py
```

## Application Menu

When you run the program, the following menu will appear:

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

### 1. Add a Task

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

### 4. Delete a Task

```text
Enter your choice: 4
Enter task ID to delete: 2

Task deleted successfully.
```

## Data Storage

Task information is stored in `tasks.txt` using the following format:

```text
1 | Learn Python | complete
2 | Build a Python Project | incomplete
```

The application uses Python file handling to read and write task information, allowing users to access their saved tasks even after restarting the program.

## Learning Objectives

Through this project, I practiced and improved my understanding of:

- Creating and organizing Python functions.
- Working with dictionaries and key-value pairs.
- Implementing CRUD operations (Create, Read, Update, Delete).
- Reading and writing data using text files.
- Handling user input through a command-line interface.
- Using the OS module to check file existence.
- Building a simple application with persistent data storage.

## Future Improvements

- Add task editing functionality.
- Add input validation and error handling.
- Implement task priorities (Low, Medium, High).
- Add task deadlines.
- Improve the user interface.
- Implement JSON or SQLite for data storage.

---

**Author:** Wirdana

**Language:** Python

**Project Type:** Beginner Python Project
