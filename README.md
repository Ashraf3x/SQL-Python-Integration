## SQL & Python Practice Project

## About This Project
This is a personal practice project I built as part of my learning journey as a Backend Developer.
The main goal is to strengthen my SQL skills, gain hands-on experience with relational databases, and understand how to retrieve and work with structured data using SQL and Python.
I used the Chinook database as a practice dataset to apply database concepts and work with relational data through practical exercises.
This project is mainly focused on learning, practicing, and improving my technical skills through hands-on implementation.

## Learning Objectives
- Improve SQL querying skills.
- Understand relational database structures and relationships.
- Practice working with multiple related tables.
- Learn how to integrate Python with SQLite.
- Gain practical experience working with database query results.

## Technologies & Tools
- **Python 3.12** – Data handling and scripting.
- **SQLite & SQL** – Relational databases and querying.
- **Pandas** – Working with query results.
- **Matplotlib** – Data visualization.
- **Jupyter Notebook** – Development environment.

## Topics Practiced
- Database schema, Primary Keys, Foreign Keys, and relationships.
- SQL queries, JOINs, aggregations, and grouping.
- Python integration with SQLite.
- Data manipulation using Pandas.
- Exporting query results to CSV.
- Creating visualizations and a simple dashboard.
## Practical Exercises

- Sales and invoice analysis.
- Customer purchase analysis.
- Track, genre, and artist analysis.

## Project Structure

```text
Chinook-Database-Practice/
│
├── database/
│   └── Chinook_Sqlite.sqlite
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── kpis.csv
│   ├── monthly_sales.csv
│   ├── customer_analysis.csv
│   ├── top_tracks.csv
│   ├── genre_analysis.csv
│   ├── artist_analysis.csv
│   └── sales_dashboard.png
│
├── README.md
└── .gitignore
```

## Dashboard

![Sales Dashboard](outputs/sales_dashboard.png)

## What I Learned
Working on this project gave me practical experience with relational databases, SQL querying, database relationships, and integrating Python with SQLite.
It also helped me better understand how to retrieve and work with structured data, which is an important skill in backend development.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Ashraf3x/SQL-Python-Integration.git
   ```

2. Navigate to the project directory:

   ```bash
   cd SQL-Python-Integration
   ```

3. Install the required libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/analysis.ipynb` and run the cells sequentially.

**Note:** Make sure the Chinook SQLite database is available in the `database` directory before running the notebook.
## Project URL

 [roadmap.sh/projects/querying-sql-python](https://roadmap.sh/projects/querying-sql-python)
## Note

This is a personal learning and practice project, not a production application. Its purpose is to apply database concepts, experiment with SQL queries, and improve my practical programming skills.

