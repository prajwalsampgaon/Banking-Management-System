# Banking Management System 💳

A simple **console-based banking application** built in Java using **JDBC** and **MySQL**.  
The project demonstrates core concepts of user authentication, account management, and secure transaction handling.

---

## 🚀 Features
- **User Registration & Login**
- **Open New Bank Account**
- **Credit Money**
- **Debit Money**
- **Transfer Money (between accounts)**
- **Check Account Balance**
- **Transaction Security using PIN**
- Proper handling of **commits/rollbacks** for safe transactions

---

## 🛠️ Tech Stack
- **Java (JDK 17+)**
- **MySQL (8.0+)**
- **JDBC Driver**: `mysql-connector-j`
- **IDE**: IntelliJ IDEA / Eclipse (recommended)

---

## 🗄️ Database Setup

Create a new database:
```sql
CREATE DATABASE banking_system;
USE banking_system;
-- User table
CREATE TABLE user (
    full_name VARCHAR(255),
    email VARCHAR(255) PRIMARY KEY,
    password VARCHAR(255)
);

-- Accounts table
CREATE TABLE accounts (
    account_number BIGINT PRIMARY KEY,
    full_name VARCHAR(255),
    email VARCHAR(255),
    balance DECIMAL(10,2),
    security_pin CHAR(4)
);
