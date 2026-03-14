# Online-Banking-System
# 🏦 Banking Management System (Python + MySQL + Email OTP)

A **command-line Banking Management System** built using **Python, MySQL, and Email OTP authentication**.  
This project simulates basic banking operations such as **account creation, deposit, withdrawal, PIN management, and email notifications**.

It also includes **OTP verification via email** and **HTML email templates** for secure account creation and greetings.

---

# 🚀 Features

### 👤 Account Management
- Create new bank accounts
- Email OTP verification
- Store user details in MySQL database

### 💳 Transactions
- Deposit money
- Withdraw money
- Balance validation

### 🔐 Security
- PIN generation with OTP verification
- PIN change functionality
- Email verification

### 📄 Account Information
- Mini statement with balance details

### 🛠 Admin Features
- View all account details
- Export account data to a text file

### 📧 Email System
- OTP verification emails
- Greeting emails for special occasions

---

# 🛠 Technologies Used

- Python
- MySQL
- PyMySQL
- SMTP Email Service
- HTML Email Templates
- Regular Expressions

---

# 📂 Project Structure

```
Banking-Management-System
│
├── banking.py
├── details.txt
├── README.md
```

---

# 🗄 Database Setup

Create database and table in MySQL.

```sql
CREATE DATABASE banking;

USE banking;

CREATE TABLE accounts (
    acc_num INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    balance FLOAT,
    pin INT
);
```

---

# ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/banking-management-system.git
```

### 2️⃣ Install required libraries

```bash
pip install pymysql
```

---

# ▶️ Run the Program

```bash
python banking.py
```

---

# 📋 Menu Options

```
1. Account Creation
2. Deposit
3. Withdrawal
4. Mini Statement
5. Pin Generation
6. Get all Details
7. Change Pin
8. Send Greetings
9. Exit
```

---

# 📧 Email Configuration

Update these lines with your Gmail and **App Password**.

```python
server.login("your_email@gmail.com","app_password")
```

You must enable **Google App Passwords** to send emails.

---

# 🔐 Security Note

Do **NOT upload real email passwords to GitHub**.  
Use environment variables or `.env` files instead.

---

# 📸 Example Output

```
Welcome To Banking Management

---- Choose Your Option ----
1. Account Creation
2. Deposit
3. Withdrawal
4. Mini Statement
5. Pin Generation
6. Get all Details
7. Change Pin
8. Send Greetings
9. Exit
```

---

# 🌟 Future Improvements

- GUI interface using Tkinter
- Transaction history
- SMS OTP verification
- Password encryption
- Web version using Flask or Django

---

# 👨‍💻 Author

Bhavani Salguti
