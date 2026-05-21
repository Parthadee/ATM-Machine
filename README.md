# 🏧 ATM Banking System

## 📌 Project Overview
This is a Python-based **Smart ATM Banking System** developed using **Object-Oriented Programming (OOP)** concepts.  
The project simulates the core functionalities of a real ATM machine, allowing users to securely manage their bank account operations through a command-line interface.

Users can:
- Create and manage a secure PIN
- Deposit money into their account
- Withdraw available balance
- Check account balance
- Change their ATM PIN
- View complete transaction history with timestamps

The project also includes **input validation, exception handling, and transaction management**, making it an excellent beginner-to-intermediate Python application for understanding real-world banking system logic.

---

## 🚀 Features
- 🔐 **Secure PIN Creation** → Create a protected 4-digit ATM PIN
- 💵 **Money Deposit** → Deposit funds with automatic transaction recording
- 💳 **Cash Withdrawal** → Withdraw money with insufficient balance checks
- 📈 **Balance Inquiry** → Instantly check available account balance
- 🔄 **PIN Change Facility** → Update ATM PIN securely
- 🧾 **Transaction History** → Track deposits and withdrawals with date & time
- ⚠️ **Error Handling & Validation** → Prevent invalid entries and unauthorized access

---

## 🛠️ Technologies Used
- **Programming Language:** Python 3
- **Concepts Used:** Object-Oriented Programming (OOP)
- **Python Module:**
  - `datetime` → Used for storing transaction timestamps

---

## 📂 Project Structure
```bash
ATM-Machine/
│── atm.py          # Main Python source file
│── README.md       # Project documentation

---

## 🖥️ How to Run
1. Clone this repository:  
   git clone https://github.com/your-username/ATM-Machine.git

2. Open the Project Directory
cd ATM-Machine

3. Run the program:
python atm.py

## 📸 Sample Execution

Create a 4-digit ATM PIN: 1234
Confirm your PIN: 1234

PIN created successfully!

Enter your PIN: 1234
Enter amount to deposit: 5000

₹5000 deposited successfully.
Available Balance: ₹5000.0

========== Transaction History ==========
2026-05-21  14:35:10 | Deposit  | ₹5000.0
=========================================

## 🎯 Key Learning Outcomes
- Understanding Python classes and objects  
- Implementing OOP concepts in real-world projects  
- Working with methods, constructors, and attributes  
- Managing user authentication using PIN verification  
- Recording transactions using the `datetime` module  
- Building a simple banking management system  

## 🔮 Future Improvements
- 👥 Support for multiple user accounts  
- 🗄️ Database integration using SQLite/MySQL  
- 🖼️ GUI-based ATM system using Tkinter or PyQt  
- 🔒 Advanced security features and account verification  
- ☁️ Cloud-based transaction storage  
- 📱 Mobile banking simulation features  

📜 License
This project is licensed under the MIT License – you are free to use, modify, and distribute it.
