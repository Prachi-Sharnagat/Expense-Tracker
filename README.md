

# 📊 Advanced Expense Analyzer (Python/Jupyter)

A powerful, data-driven expense tracker and analysis tool built using **Python**, **Pandas**, and **Matplotlib**. This script focuses on detailed logging, monthly summaries, and insightful data visualization.

---

## ✨ Features

* **Data Logging (CSV):** Automatically records expenses (Date, Category, Description, Amount).
* **Structured Storage:** Expenses are saved into **monthly CSV files** (e.g., `2025_11_expenses.csv`) for easy organization and retrieval.
* **Data Analysis:** Functions to calculate **Total Spent**, **Average Daily Spend**, and **Category-wise Breakdown**.
* **Visualization:** Generates **Pie Charts** (Category Distribution) and **Line Graphs** (Daily Spending Trend) using Matplotlib.
* **Simulated Logging:** Includes a function (`log_expense_simulation`) to easily add sample data or log expenses programmatically.

---

## 🛠️ Tech Stack & Dependencies

1.  **Python 3.x**
2.  **Pandas:** For data manipulation, reading/writing CSVs, and generating summaries.
3.  **Matplotlib:** For creating powerful data visualizations (charts/graphs).
4.  **`os` / `datetime`:** For file handling and date management.

---

## 🚀 How to Run Locally

Since this is designed to run as a script or within a Jupyter Notebook environment, the steps are slightly different:

1.  **Clone the repository** (if applicable, otherwise save the code to a file like `expense_analyzer.py` or use a Jupyter Notebook).
    ```bash
    git clone: (https://github.com/Prachi-Sharnagat/Expense-Tracker)
    ```
2.  **Install Required Libraries:** You must have the necessary data science libraries installed.
    ```bash
    pip install pandas matplotlib
    ```
3.  **Run the Script/Notebook:**
    * **Jupyter Notebook:** Open the file in Jupyter/Colab and run the cells sequentially.
    * **Python Script:** Run the file from your terminal (though plots may require adjustments for non-notebook environments).
        ```bash
        python expense_analyzer.py
        ```
    * **Note:** The script will automatically create an `expenses/` folder and save your expense data files inside it.

---

## 📂 Data Example (Output)

Expenses are saved in a detailed CSV format (e.g., `expenses/2025_11_expenses.csv`):

| Date | Category | Description | Amount |
| :--- | :--- | :--- | :--- |
| 2025-11-04 | Food | Dinner delivery | 650 |
| 2025-11-04 | Shopping | New T-shirt | 700 |
| 2025-11-03 | Transport | Bus ticket | 120 |
| ... | ... | ... | ... |

---

## 👩‍💻 Contributors

1.  Prachi Sharnagat
2.  Mansi Gupta
3.  Tejal Bhagat
