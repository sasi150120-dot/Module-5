# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Person:
    def getname(self):
        self.name = input("Enter Name: ")

class Employee(Person):
    def getemp(self):
        self.getname()
        self.salary = int(input("Enter Salary: "))

    def display(self):
        print("Employee Name:", self.name)
        print("Salary:", self.salary)

class Patient(Person):
    def getpat(self):
        self.getname()
        self.disease = input("Enter Disease: ")

    def display(self):
        print("Patient Name:", self.name)
        print("Disease:", self.disease)

e = Employee()
e.getemp()
e.display()

p = Patient()
p.getpat()
p.display()
```
## Sample Output
```
Enter Name: Arun
Enter Salary: 25000
Employee Name: Arun
Salary: 25000

Enter Name: Ravi
Enter Disease: Fever
Patient Name: Ravi
Disease: Fever
```
## Result
Thus, the Python program to input and display Employee and Patient details using Hierarchical Inheritance was successfully executed.
