# 🧑‍💼 Employee Data Analyzer

The **Employee Data Analyzer** is a Java-based system designed to manage and analyze employee data efficiently. It demonstrates core Java concepts such as **Object-Oriented Programming (OOP)**, **Exception Handling**, **Multithreading**, and **Data Manipulation**.

This project is ideal for learning how to build structured, maintainable, and concurrent Java applications with a real-world use case.

---

## 🚀 Features

- ✅ Add, retrieve, filter, and sort employee data
- ⚙️ Process data concurrently using Java **multithreading**
- 🧠 Learn key **OOP principles** with custom Java classes
- 🛡️ Handle errors gracefully using **custom exceptions**
- 📂 Modular codebase with clear separation of concerns

---

## 🔧 How It Works

The system operates through a series of well-defined components:

1. **Employee Class**
   - Represents an employee's data including ID, name, department, and salary.

2. **EmployeeManager**
   - Manages a list of employees with capabilities to:
     - Add new employees
     - Retrieve employees by ID or filter by department
     - Sort employees by salary, name, etc.

3. **EmployeeProcessor**
   - Processes employee data in **separate threads** to showcase multithreading.

4. **EmployeeNotFoundException**
   - A **custom exception** thrown when an employee is not found during search or filter operations.

5. **EmployeeDataAnalyzer (Main Class)**
   - Brings everything together.
   - Demonstrates the overall functionality of the system.
   - Includes a sample use-case scenario.

---

---
## 🖥️ Getting Started

### 📋 Prerequisites

- Java JDK 8 or above installed
- Any Java IDE (IntelliJ, Eclipse) or terminal/command line

### ▶️ Run the Application

1. **Clone the Repository**
   git clone https://github.com/your-username/employee-data-analyzer.git
   cd employee-data-analyzer
2. **Compile the Source file**
    javac src/*.java
3. **Run the main Program**
   java src/EmployeeDataAnalyzer
---

### 🤝 Contributions
- Contributions, bug reports, and feature requests are welcome! Feel free to:

- Fork the repo

- Create your feature branch

- Commit and push

- Open a pull request
