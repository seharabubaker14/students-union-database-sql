# students-union-database-sql
A relational database to manage a Students' Union: students, society memberships, events, attendance and finances.

## What it shows
- Database design from an ERD, normalised to third normal form (3NF)
- Data integrity enforced with primary keys, foreign keys, NOT NULL and CHECK constraints
- Six reporting queries covering membership, event attendance and finances
- GDPR considerations: data minimisation, retention periods and role-based access

## Files
- `structure.sql`: creates the tables and constraints
- `data.sql`: inserts sample data
- `queries.sql`: the six reporting queries
- `ERD.png`: entity-relationship diagram

## How to run
1. Open a SQLite tool such as DB Browser for SQLite
2. Run `structure.sql`, then `data.sql`
3. Run the queries in `queries.sql`

## ERD
![ERD](ERD.png)

## Context
First-year project for my BSc Cyber Security and Digital Forensics at Leeds Beckett University.
