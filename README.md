# 🧮 Angular Calculator (Service-Based Architecture)

**📅 Date:** 1st April 2026

---

## 📘 Problem Statement

You are required to design and develop a working calculator application using Angular. The application must be capable of performing basic arithmetic operations.

A key constraint of this task is that **no calculation logic should be implemented at the component level**. All computational operations must be handled through a dedicated Angular service.

---

## 🎯 Objective

The goal of this assignment is to:

* Understand **separation of concerns** in Angular
* Learn how to use **services for business logic**
* Implement **dependency injection**
* Build a functional UI that interacts with backend logic cleanly

---

## ⚙️ Features Implemented

* Display current result dynamically
* Perform arithmetic operations:

  * Addition (+)
  * Subtraction (−)
  * Multiplication (×)
  * Division (÷)
* Clear/reset functionality
* Input-based number entry
* Error handling for division by zero

---

## 🧱 Architecture Overview

### 📌 Component (UI Layer)

* Handles user interactions (button clicks)
* Takes input from the user
* Displays results
* Delegates all calculations to the service

### 📌 Service (Logic Layer)

* Contains all arithmetic operations
* Maintains the current calculator state
* Ensures reusability and clean code structure

---

## 🔄 Working Flow

1. User enters a number in the input field
2. User clicks an operation button (e.g., +, −, ×, ÷)
3. Component calls the corresponding method in the service
4. Service performs the calculation and returns the result
5. Component updates the UI with the new value


## ✅ Key Learnings

* Importance of **modular design in Angular**
* Using **services to isolate business logic**
* Benefits of **dependency injection**
* Writing cleaner, maintainable, and testable code



## 🏁 Conclusion

This project successfully demonstrates how Angular services can be used to manage business logic while keeping components focused on presentation and interaction. The implementation adheres strictly to the problem constraints and showcases clean architectural practices.
