🏦 ATM Console System (C++)

A console-based ATM simulation system built using C++, designed to demonstrate
core programming concepts such as file handling, input validation, and basic business logic.

This project simulates real ATM operations including withdrawals, deposits, balance checks,
and daily withdrawal limits.

🚀 Features
🔐 Authentication

Login using Account Number and PIN Code

Credentials loaded securely from file

💰 ATM Operations

Quick Withdraw (predefined amounts)

Normal Withdraw (custom amount, must be divisible by 5)

Deposit money

Check current balance

Logout and re-login

📊 Business Logic

Daily withdrawal limit (default: 3000)

Prevents overdraft withdrawals

Input validation for all numeric fields

Updates client balance persistently in file

🗂 Data Storage

The system uses file-based storage (no database):

File Name	Purpose
Clients Data.txt	Stores clients accounts and balances
.gitignore	Prevents sensitive runtime files from being committed

⚠️ The repository contains a sample data file only.
Real client data should never be committed.

🧠 Concepts Used

C++ Fundamentals

Structs

Enums

Functions & modular design

File handling (fstream)

Input validation

Business rule enforcement (daily limits)

Console UI formatting

▶️ How to Compile & Run
🔹 Requirements

C++ compiler (GCC / MinGW / MSVC)

Windows (recommended)


g++ main.cpp -o ATM-System

ATM-System

🔑 Sample Login Credentials
You can use the sample data to test the system:

Account Number: 1001
PIN Code: 1234


ATM-Console-System/
│
├── main.cpp
├── Clients Data.txt   (sample data)
├── .gitignore
└── README.md




🛠 Possible Improvements (Future Work)

Encrypt PIN codes

Store daily withdrawal history with date reset

Add admin panel for managing clients

Replace file storage with a database

Improve UI / cross-platform support

👤 Author

Mohamed Aboelmaged
Junior C++ / C# Developer
Learning software development through hands-on projects and problem solving.

📌 GitHub: https://github.com/mohamed2003-mgd

⭐ Notes

This project is educational, built to practice logical thinking and real-world scenarios.
Feedback and suggestions are always welcome.
