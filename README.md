# Week 3 SQL Assignment: Transactions & `student` Table

SQL scripts practicing table creation, record insertion, conditional updates, and transaction control.

## Repository Structure

```text
week-3-transactions-student-table/
├── README.md
├── .gitignore
└── sql/
    ├── 01_create_student_table.sql
    ├── 02_insert_students.sql
    └── 03_update_student_age.sql
```

## Scripts Included

- `sql/01_create_student_table.sql` — Creates the `student` table (`id`, `fullName`, `age`).
- `sql/02_insert_students.sql` — Inserts 3 student records wrapped in a transaction.
- `sql/03_update_student_age.sql` — Updates the age of the student with `id = 2` to `20` inside a transaction.

## How to Run

1. Open your SQL client or CLI connected to your database server.
2. Select or create your target database.
3. Run the scripts in `sql/` in numerical order (`01` → `02` → `03`).
