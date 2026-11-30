# 💰 Personal Income & Expense Tracker

A Python-based console application designed to manage personal finances by recording income and expenses, tracking payment methods, and generating financial reports.

## 📌 Project Overview

The Personal Income & Expense Tracker is a command-line application developed using Python.

It allows users to record their daily financial transactions, monitor income and spending, manage transaction records, and analyse their financial activities through category-wise, monthly, and payment-mode reports.

The application uses CSV file handling to store transaction data persistently.

## 🚀 Features

### 1. Transaction Management
- ➕ Add new income transactions.
- ➖ Add new expense transactions.
- 📋 View all financial transactions.
- 🔍 Search transactions using unique Transaction IDs.
- ✏️ Update existing transactions.
- 🗑️ Delete transactions.
- 🔐 Generate unique IDs, including after deletion.

### 2. Payment Mode Tracking
Supports three payment methods:
- 💳 Card
- 💵 Cash
- 🌐 Online

### 3. Financial Summary
- Calculate total income.
- Calculate total expenses.
- Calculate available balance.
- Count income and expense transactions.
- Calculate average transaction amount.

### 4. Category-wise Analysis
- Analyse income by category.
- Analyse expenses by category.
- Calculate total amounts for individual categories.

### 5. Highest & Lowest Expense Analysis
- Identify the highest expense.
- Identify the lowest expense.
- Display transaction category, description, amount, and payment mode.

### 6. Monthly Financial Report
- Calculate monthly income.
- Calculate monthly expenses.
- Calculate monthly remaining balance.
- Display overall income and expenses across recorded months.

### 7. Payment Mode Analysis
- Analyse income received through each payment mode.
- Analyse expenses made through each payment mode.
- Calculate payment-mode-wise financial balance.
- Display overall income, expenses, and balance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| CSV Module | Reading and writing transaction data |
| OS Module | File existence and management |
| Datetime Module | Date and time handling |

## 🧠 Python Concepts Applied

- Variables and data types
- Conditional statements
- Loops
- Functions
- Lists and dictionaries
- List comprehensions
- Lambda functions
- Exception handling
- File handling
- CSV operations
- Date and time operations
- Data aggregation
- Sorting and filtering

## 📂 Project Structure

```text
Personal_Expense_Tracker/
│
├── expense_tracker.py
├── expenses.csv
├── README.md
└── .gitignore
```

## 📊 CSV Data Structure

The application stores financial transactions in a CSV file.

| Column | Description |
|---|---|
| ID | Unique transaction ID |
| Date | Transaction date |
| Type | Income or Expense |
| Category | Transaction category |
| Description | Transaction details |
| Amount | Transaction amount |
| Payment Mode | Online, Cash, or Card |

### Sample Transaction Data

| ID | Type | Category | Amount | Payment Mode |
|---|---|---|---:|---|
| 1 | Income | Salary | 30000 | Online |
| 2 | Expense | Food | 500 | Cash |
| 3 | Expense | Shopping | 1500 | Card |
| 4 | Income | Freelancing | 5000 | Online |

## ⚙️ Installation & Execution

### Prerequisites
- Python 3.x
- Visual Studio Code or any Python IDE

### Step 1: Clone the repository

```bash
git clone https://github.com/Varun6721/Personal-Expense-Tracker.git
```

### Step 2: Navigate to the project directory

```bash
cd Personal-Expense-Tracker
```

### Step 3: Run the application

```bash
python expense_tracker.py
```

The application will automatically initialise the CSV file if it does not exist.

## 📈 Financial Calculation

The application calculates the available balance using:

**Available Balance = Total Income − Total Expenses**

It also calculates payment-mode-wise income, expenses, and balance.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building a Python application from scratch.
- Managing financial records using CSV files.
- Implementing CRUD operations.
- Validating user input.
- Handling exceptions.
- Working with dictionaries and lists.
- Performing financial calculations.
- Generating monthly and category-wise reports.
- Analysing transaction data.

## 🔮 Future Enhancements

- Interactive graphical user interface.
- Data visualisation using Matplotlib.
- Expense and income trend analysis.
- Budget setting and budget alerts.
- Export financial reports to Excel and PDF.
- Search and filter transactions by date range.
- Database integration using MySQL or SQLite.

## 👨‍💻 Author

**Varun Krishna Gopu**

B.Tech – Computer Science and Engineering (Data Science), 2025

- GitHub: [Varun6721](https://github.com/Varun6721)
- LinkedIn: [Varun Krishna Gopu](https://www.linkedin.com/in/varun-krishna-gopu-b64797293/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Built with Python | Personal Finance Management | Data Analysis**
