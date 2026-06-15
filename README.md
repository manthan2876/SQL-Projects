# SQL in Data Science: Chinook Database Analysis

This project demonstrates how to bridge the gap between Python and SQL by analyzing the **Chinook Database** (a sample SQLite database representing a digital music store). It is submitted as a project solution for [roadmap.sh](https://roadmap.sh).

By querying the database directly from a Jupyter/Colab Notebook using Python's `sqlite3` library and loading the results into `pandas` DataFrames, this project answers key business questions and visualizes the findings.

## 🚀 Live Demo / Code
- **Colab Notebook:** [Link to your Google Colab or GitHub Notebook here]
- **Roadmap.sh Profile:** [Link to your roadmap.sh profile here]

## 🛠️ Technologies Used
- **Python 3**
- **SQLite (`sqlite3`)** - For serverless database querying.
- **Pandas** - For data manipulation and tabular representation.
- **Matplotlib** - For data visualization.
- **Jupyter Notebook / Google Colab** - For interactive code execution.

## 📊 Business Questions Answered
The notebook explores the database schema and writes complex SQL queries (`JOIN`, `GROUP BY`, `ORDER BY`, aggregates) to answer the following:
1. **Which are the 10 best-selling tracks?** (Calculated by joining `Track` and `InvoiceLine` tables).
2. **Which country generates the most revenue?** (Calculated by grouping the `Invoice` table by `BillingCountry`).
3. **Who is the top-performing sales employee?** (Calculated by linking `Employee`, `Customer`, and `Invoice` tables).

## 📈 Visualizations
The project includes a **Matplotlib** horizontal bar chart visualizing the top 10 best-selling tracks, demonstrating how to seamlessly move aggregated data from a SQL engine into a Python plotting library.

## 💻 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone 
   cd chinook-sql-analysis

```

2. **Install the required libraries:**
```bash
pip install pandas matplotlib

```


*(Note: `sqlite3` and `urllib` are part of the Python Standard Library).*
3. **Run the Notebook:**
Open `querying_SQL.ipynb` in Jupyter Notebook, VS Code, or upload it to Google Colab. The code is designed to automatically download the `Chinook_Sqlite.sqlite` file if it is not present in your directory.

## Project URL:

Querying with SQL & Python: https://roadmap.sh/projects/querying-sql-python

## 🧠 What I Learned

Through this project, I strengthened my understanding of:

* Exploring database schemas programmatically using `sqlite_master`.
* Writing multi-table `JOIN` statements to extract meaningful business insights.
* Transitioning data from a relational database into **Pandas DataFrames** for advanced analysis.
* Understanding the architectural benefit of performing heavy aggregations in SQL before moving the summarized data into memory with Python.