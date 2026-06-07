# Secure-Cloud-System_codealpha
Flask-based secure web application designed to demonstrate modern cloud data security
🔐 Secure Cloud Data Storage System
📌 Overview

This project is a Flask-based secure web application that demonstrates how user data can be protected using multiple security layers such as authentication control, encryption, and database security. It simulates a real-world secure registration system where only authorized users can register and all sensitive data is safely stored.

🎯 Objective

To build a secure cloud-ready system that:

Controls access using a Capability Code (ADMIN2026)
Prevents SQL Injection attacks using ORM (SQLAlchemy)
Encrypts passwords using AES-based Fernet encryption
Stores data securely in a SQLite database
⚙️ Technologies Used
Python (Flask Framework)
Flask-SQLAlchemy (Database ORM)
SQLite (Database)
Cryptography (Fernet Encryption)
HTML + Bootstrap (Frontend UI)
🔐 Key Features

1. Capability Code Security
Only users with the correct code ADMIN2026 can register. This acts as an access control layer.

2. Password Encryption
User passwords are encrypted using Fernet (AES encryption) before storing in the database, ensuring data privacy even if the database is exposed.

3. SQL Injection Protection
SQLAlchemy ORM is used instead of raw SQL queries, preventing malicious query attacks.

4. Duplicate User Check
System ensures that the same email cannot be registered multiple times.

🧠 Working Flow

User enters Name, Email, Password, and Capability Code → System verifies capability code → Checks if user already exists → Encrypts password → Stores data securely in SQLite database → Displays success or error message.
