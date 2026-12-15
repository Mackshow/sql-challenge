# Employee Database Analysis

This PostgreSQL coursework project models a historical employee dataset with six related tables: employees, titles, salaries, departments, department assignments, and department managers. The eight queries use joins, date and name filters, and aggregation to answer workforce questions.

[View the schema diagram](EmployeeSQL/Relational%20data%20visual%20table.png) · [Table definitions](EmployeeSQL/Table%20schemata.sql) · [Analysis queries](EmployeeSQL/Queries.sql)

## Verified results

| Query | Rows returned |
| --- | ---: |
| Employees joined to their salaries | 300,024 |
| Employees hired in 1986 | 36,150 |
| Department assignments, including department number | 331,603 |
| Sales department assignments | 52,245 |
| Sales or Development department assignments | 137,952 |

An employee can appear in more than one department, so assignment counts aren’t headcounts. All eight queries ran after importing the six bundled CSVs into a fresh local PostgreSQL-compatible database using PGlite.

## Run locally

1. Create an empty PostgreSQL database and run [Table schemata.sql](EmployeeSQL/Table%20schemata.sql) in pgAdmin or `psql`.
2. Import the CSVs from the repository root into their matching tables, in this order: `titles`, `departments`, `employees`, `dept_emp`, `dept_manager`, and `salaries`. Use CSV format with the header option enabled.
3. Run [Queries.sql](EmployeeSQL/Queries.sql). The salary and department queries return the full results, so use your SQL client’s preview or export controls if you don’t want to display hundreds of thousands of rows.

## Acknowledgments

The original coursework used pgAdmin, PostgreSQL documentation, and Bing AI (ChatGPT) for coding assistance.
