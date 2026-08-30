# 🔷 Shapes Application

A Python-based **Object-Oriented Programming (OOP)** application for managing and performing mathematical operations on different geometric shapes.

This project was built as a practical Python project to apply and strengthen concepts such as **classes, inheritance, methods, objects, lists, CRUD operations, exception handling, loops, and mathematical calculations**.

---

## 📌 Project Overview

**Shapes Application** is a console-based program that allows users to create, display, edit, delete, compare, and perform different mathematical operations on geometric shapes.

The application supports **7 different shapes**:

* Rectangle
* Square
* Triangle
* Cube
* Cylinder
* Circle
* Sphere

Each shape has its own class and operations based on its geometric properties.

---

## 🧩 Shapes & Operations

### ▫️ Rectangle

The Rectangle class provides:

* Area
* Perimeter
* Diagonal
* Aspect Ratio
* Compare Areas
* Compare Perimeters
* Compare Lengths
* Compare Widths
* Check if the rectangle is a square

It also supports:

* Add
* Display
* Edit
* Delete
* Compare
* Operations

---

### ◻️ Square

The Square class provides:

* Area
* Perimeter
* Diagonal
* Compare Areas

It also supports:

* Add
* Display
* Edit
* Delete
* Compare

---

### 🔺 Triangle

The Triangle class provides:

* Area using Heron's formula
* Perimeter
* Angles
* Hypotenuse
* Missing Leg
* Distance Between Points
* Midpoint
* Centroid
* Triangle Validity
* Triangle Type

Triangle types include:

* Equilateral
* Isosceles
* Scalene

---

### 🟦 Cube

The Cube class provides:

* Face Area
* Total Surface Area
* Volume
* Face Diagonal
* Space Diagonal
* Total Edge Length

It also supports:

* Add
* Display
* Edit
* Delete

---

### 🛢️ Cylinder

The Cylinder class provides:

* Base Area
* Base Circumference
* Volume
* Diameter
* Lateral Surface Area
* Total Surface Area

It also supports:

* Add
* Display
* Edit
* Delete

---

### 🔵 Circle

The Circle class provides:

* Area
* Circumference
* Diameter
* Radius
* Arc Length
* Sector Area
* Distance From Center
* Point Position

The application can determine whether a point is:

* Inside the circle
* Outside the circle
* On the circle

It also supports:

* Add
* Display
* Edit
* Delete
* Operations

---

### ⚪ Sphere

The Sphere class provides:

* Diameter
* Surface Area
* Volume

It also supports:

* Add
* Display
* Edit
* Delete

---

## 🏗️ Object-Oriented Programming

The project uses an inheritance-based structure.

The parent class is:

```text
Shape
```

The geometric classes inherit from it:

```text
             Shape
               │
   ┌───────────┼────────────┐
   │           │            │
Rectangle    Square      Triangle
   │
   └─────────────────────────────
   
Cube
Cylinder
Circle
Sphere
```

The `Shape` class provides common functionality such as the shape name and defines general methods such as:

* `area()`
* `perimeter()`

The child classes implement their own calculations.

---

## 🛠️ Python Concepts Used

This project was created to practice and demonstrate several Python concepts:

* Python Classes
* Objects
* Constructors
* Inheritance
* `super()`
* Methods
* Method overriding
* Encapsulation through objects
* Lists
* `while` loops
* `for` loops
* Conditional statements
* `try / except`
* `ValueError` handling
* String methods
* `lower()`
* `strip()`
* Formatted strings (f-strings)
* Mathematical calculations
* `math` module
* CRUD operations
* Nested menus
* Searching objects inside lists

---

## 📋 Application Structure

The application uses a main menu:

```text
Welcome to Shapes Application

1 - Rectangle
2 - Square
3 - Triangle
4 - Cube
5 - Cylinder
6 - Circle
7 - Sphere
8 - Exit
```

Each shape has its own menu and operations.

---

## ⚠️ Input Validation

The application includes basic input validation using `try / except`.

For example, when the user is expected to enter a number, invalid input is handled instead of immediately crashing the program.

The application also checks whether objects exist before editing or deleting them.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/wassimtatari-jpg/your-repository-name.git
```

### 2. Open the project

Open the project folder using your preferred Python IDE or code editor.

### 3. Run the Python file

```bash
python shapes.py
```

> Make sure Python 3 is installed on your computer.

---

## 📁 Project Type

**Console Application**

**Language:** Python 3

**Main Focus:** Object-Oriented Programming (OOP)

**Level:** Beginner → Intermediate

---

## 🎯 Project Goals

The main goals of this project were to:

1. Practice Object-Oriented Programming.
2. Understand inheritance and class relationships.
3. Work with objects stored inside lists.
4. Build CRUD functionality.
5. Practice exception handling.
6. Apply mathematical formulas using Python.
7. Build a multi-level console application.
8. Improve problem-solving and programming logic.

---

## 🔮 Possible Future Improvements

The current version focuses on Python fundamentals and OOP.

Possible future improvements could include:

* Separating classes into different Python modules.
* Adding stronger input validation.
* Saving data using JSON or a database.
* Adding automated tests.
* Improving the user interface.
* Adding a graphical user interface (GUI).
* Reducing repeated menu code through reusable functions.

---

## 👨‍💻 Author

**Mohamed Wassim Tatari**

Python Learner & Developer

📍 Tangier, Morocco

---

## 📅 Project Date

**29 August 2026**

---

## 📜 License

This project was created for educational and learning purposes.

