# Quick Reference Guide - RDBMS SQL Syntax

## Quick Start Examples

### 1. Create a Table

```sql
create table students (id int primary key, name varchar(50), age int, gpa double)
```

### 2. Insert Data

```sql
insert into students values (1, 'John Doe', 20, 3.75)
```

### 3. Query Data

```sql
select * from students
```

### 4. Query with Condition

```sql
select * from students where age > 20
```

### 5. Update Data

```sql
update students set gpa = 3.95 where id = 1
```

### 6. Delete Data

```sql
delete from students where id = 1
```

### 7. Drop Table

```sql
drop table students
```

---

## Syntax Reference

### CREATE TABLE

```
create table <table_name> (<col_name> <dtype> [primary key], ...)
```

**Data Types:**

- `varchar(<size>)` - String with specified length
- `int` - Integer
- `double` - Floating point number
- `ipv4` - IP address
- `interval` - Time interval

**Example:**

```sql
create table employees (emp_id int primary key, name varchar(100), salary double)
```

---

### INSERT INTO

```
insert into <table_name> values (<value1>, <value2>, ...)
```

**Value Types:**

- Integer: `123`
- Double: `123.45`
- String: `'text'` (must use single quotes)
- IP Address: `192.168.1.1`

**Example:**

```sql
insert into employees values (101, 'Alice', 75000.50)
```

---

### SELECT

```
select <columns> from <table>
[where <condition>]
[group by <columns>]
[having <condition>]
[order by <column> [asc|desc]]
[limit <number>]
```

**Select All:**

```sql
select * from employees
```

**Select Specific Columns:**

```sql
select name, salary from employees
```

**With WHERE:**

```sql
select * from employees where salary > 70000
```

**With Aggregate Functions:**

```sql
select sum(salary) from employees
select avg(salary) from employees
select max(salary) from employees
select min(salary) from employees
select count(*) from employees
```

**With GROUP BY:**

```sql
select department, avg(salary) from employees group by department
```

**With ORDER BY:**

```sql
select * from employees order by salary desc
```

**With LIMIT:**

```sql
select * from employees limit 5
```

**Mathematical Expressions:**

```sql
select name, salary * 1.1 from employees
```

---

### UPDATE

```
update <table> set <col> = <value> [, <col> = <value>] [where <condition>]
```

**Example:**

```sql
update employees set salary = 80000 where emp_id = 101
```

**Multiple Columns:**

```sql
update employees set salary = 85000, department = 'Management' where emp_id = 101
```

---

### DELETE

```
delete from <table> [where <condition>]
```

**Example:**

```sql
delete from employees where emp_id = 101
```

**Delete All:**

```sql
delete from employees
```

---

### DROP TABLE

```
drop table <table_name>
```

**Example:**

```sql
drop table employees
```

---

## Operators

### Comparison Operators

- `=` - Equal
- `!=` - Not equal
- `<` - Less than
- `>` - Greater than
- `<=` - Less than or equal
- `>=` - Greater than or equal

### Logical Operators

- `AND` - Logical AND
- `OR` - Logical OR

### Mathematical Operators

- `+` - Addition
- `-` - Subtraction
- `*` - Multiplication
- `/` - Division

---

## Aggregate Functions

- `SUM(column)` - Sum of values
- `AVG(column)` - Average of values
- `MAX(column)` - Maximum value
- `MIN(column)` - Minimum value
- `COUNT(*)` - Count of rows

---

## Important Notes

1. **String values** must be in **single quotes**: `'John Doe'`
2. **Each query must end with Enter** (newline)
3. **Table and column names** are case-sensitive
4. **Primary key** is specified after data type: `id int primary key`
5. **WHERE clause is optional** for UPDATE and DELETE (but recommended!)
6. **Use `*`** to select all columns

---

## Common Patterns

### Find records matching condition

```sql
select * from table where column = 'value'
```

### Calculate totals

```sql
select sum(amount) from transactions
```

### Group and aggregate

```sql
select category, sum(amount) from transactions group by category
```

### Top N records

```sql
select * from table order by column desc limit 10
```

### Update based on condition

```sql
update table set column = new_value where condition
```

### Delete matching records

```sql
delete from table where condition
```
