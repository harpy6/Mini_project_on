# 📊 Daily Expense Tracker (Python)

## 📌 Project Overview

Managing daily expenses manually is time-consing and often leads to overspending. This **Daily Expense Tracker** is a Python-based project designed to help individuals or organizations **record, analyze, and manage expenses efficiently** using structured data and basic analytics.

The project supports **multiple expense categories**, performs **numerical analysis using NumPy**, and is designed to be **extensible** for CSV, Excel, and HTML-based reporting.

---

## 🎯 Objectives

* Record daily expenses in a structured manner
* Categorize expenses (salary, manufacturing, operational, etc.)
* Analyze spending patterns using Python & NumPy
* Prevent overspending through data-driven insights
* Enable export and reporting in multiple formats

---

## 🛠️ Technologies Used

* **Python 3**
* **NumPy** – for numerical calculations and analysis
* **Jupyter Notebook** – interactive development and testing
* *(Planned)* Pandas – for CSV/Excel handling

---

## 📂 Project Structure

```
Daily_Expense_Tracker/
│
├── Daily_Expense_Tracker.ipynb   # Main notebook
├── data/                         # Input expense files (CSV / Excel)
├── outputs/                      # Reports (CSV, Excel, HTML)
└── README.md                     # Project documentation
```

---

## ✨ Key Features

### 🔹 Expense Recording

* Add daily expenses with amount and category
* Supports multiple expense types such as:

  * Salary expenses
  * Manufacturing expenses
  * Administrative & operational costs

### 🔹 Data Analysis

* Total expenses calculation
* Category-wise expense breakdown
* Average daily spending
* Monthly and yearly expense summaries

### 🔹 Error Handling

* Handles invalid numeric inputs
* Prevents calculation errors such as empty datasets

### 🔹 Automation (Planned Enhancements)

* Automatic fetching of expenses from CSV / Excel files
* Auto-generated financial summaries
* Intelligent suggestions for cost reduction

---

## 📊 Sample Input Format (CSV / Excel)

| Day | Category      | Expense_Type | Amount |
| --- | ------------- | ------------ | ------ |
| 1   | Operations    | Salary       | 25000  |
| 2   | Manufacturing | Raw Material | 18000  |
| 3   | Admin         | Utilities    | 4000   |

---

## 📈 Sample Output

* Total Monthly Expense
* Category-wise Expense Percentage
* Highest & Lowest Expense Days
* Exportable Reports (CSV / Excel / HTML)

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/daily-expense-tracker.git
```

2. Navigate to the project folder

```bash
cd daily-expense-tracker
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run `Daily_Expense_Tracker.ipynb`

---

## 🔮 Future Scope

* AI-based expense prediction
* Budget alerts & notifications
* Dashboard using Streamlit / Power BI
* Integration with bank statements

---

## 👨‍💻 Author

**Prashant Thakur**
Aspiring Data Analyst | Python | AI & Finance

---

## 📜 License

This project is licensed under the **MIT License** – free to use, modify, and distribute.

---

⭐ *If you like this project, don’t forget to star the repository!*
