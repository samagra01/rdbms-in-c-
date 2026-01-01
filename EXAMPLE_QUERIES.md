# Example SQL Queries for RDBMS Implementation

This document contains example SQL queries that you can run on the RDBMS system.

## Table of Contents

1. [CREATE TABLE](#create-table)
2. [INSERT INTO](#insert-into)
3. [SELECT](#select)
4. [UPDATE](#update)
5. [DELETE](#delete)
6. [DROP TABLE](#drop-table)

---

## CREATE TABLE

### Basic Table Creation

```sql
create table students (id int primary key, name varchar(50), age int, gpa double)
```

```sql
create table employees (emp_id int primary key, emp_name varchar(100), salary double, department varchar(50))
```

```sql
create table products (product_id int primary key, product_name varchar(200), price double, quantity int)
```

### Table with Different Data Types

```sql
create table network_devices (device_id int primary key, device_name varchar(100), ip_address ipv4, status varchar(20))
```

```sql
create table events (event_id int primary key, event_name varchar(100), duration interval, location varchar(50))
```

---

## INSERT INTO

### Inserting Records

```sql
insert into students values (1, 'John Doe', 20, 3.75)
```

```sql
insert into students values (2, 'Jane Smith', 21, 3.90)
```

```sql
insert into students values (3, 'Bob Johnson', 19, 3.50)
```

```sql
insert into employees values (101, 'Alice Brown', 75000.50, 'Engineering')
```

```sql
insert into employees values (102, 'Charlie Wilson', 65000.00, 'Sales')
```

```sql
insert into products values (1001, 'Laptop', 999.99, 50)
```

```sql
insert into products values (1002, 'Mouse', 29.99, 200)
```

### Inserting with IP Address

```sql
insert into network_devices values (1, 'Router-01', 192.168.1.1, 'active')
```

```sql
insert into network_devices values (2, 'Switch-01', 192.168.1.10, 'active')
```

---

## SELECT

### Basic SELECT Queries

```sql
select * from students
```

```sql
select name, age from students
```

```sql
select emp_name, salary from employees
```

### SELECT with WHERE Clause

```sql
select * from students where age > 20
```

```sql
select name, gpa from students where gpa >= 3.75
```

```sql
select emp_name, salary from employees where salary > 70000
```

```sql
select * from products where price < 100
```

```sql
select * from students where age = 20
```

```sql
select * from students where name = 'John Doe'
```

### SELECT with AND/OR Conditions

```sql
select * from students where age > 19 and gpa > 3.5
```

```sql
select * from employees where salary > 70000 or department = 'Sales'
```

```sql
select * from students where age < 20 or gpa >= 3.9
```

### SELECT with Comparison Operators

```sql
select * from students where age >= 20
```

```sql
select * from products where price <= 50
```

```sql
select * from students where age != 20
```

### SELECT with Mathematical Expressions

```sql
select name, age + 1 from students
```

```sql
select name, salary * 1.1 from employees
```

```sql
select product_name, price * quantity from products
```

```sql
select name, gpa * 100 from students
```

### SELECT with Aggregate Functions

```sql
select sum(salary) from employees
```

```sql
select avg(gpa) from students
```

```sql
select max(age) from students
```

```sql
select min(price) from products
```

```sql
select count(*) from students
```

```sql
select count(*) from employees where department = 'Engineering'
```

### SELECT with GROUP BY

```sql
select department, sum(salary) from employees group by department
```

```sql
select department, avg(salary) from employees group by department
```

```sql
select age, count(*) from students group by age
```

### SELECT with ORDER BY

```sql
select * from students order by gpa
```

```sql
select * from students order by gpa desc
```

```sql
select * from employees order by salary desc
```

```sql
select name, age from students order by age asc
```

### SELECT with LIMIT

```sql
select * from students limit 5
```

```sql
select * from employees order by salary desc limit 3
```

### SELECT with Multiple Clauses

```sql
select department, avg(salary) from employees where salary > 60000 group by department
```

```sql
select age, count(*) from students where gpa > 3.5 group by age order by age
```

```sql
select * from students where age > 19 order by gpa desc limit 5
```

### SELECT with Aliases (AS)

```sql
select name as student_name, gpa as grade_point_average from students
```

```sql
select sum(salary) as total_payroll from employees
```

---

## UPDATE

### Basic UPDATE

```sql
update employees set salary = 80000 where emp_id = 101
```

```sql
update students set gpa = 3.95 where id = 1
```

```sql
update products set price = 899.99 where product_id = 1001
```

### UPDATE Multiple Columns

```sql
update employees set salary = 85000, department = 'Management' where emp_id = 101
```

---

## DELETE

### Basic DELETE

```sql
delete from students where id = 3
```

```sql
delete from employees where salary < 60000
```

```sql
delete from products where quantity = 0
```

---

## DROP TABLE

### Drop a Table

```sql
drop table students
```

```sql
drop table employees
```

```sql
drop table products
```

---

## Complete Example Workflow

Here's a complete example of creating a table, inserting data, and querying it:

```sql
-- Step 1: Create a table
create table customers (customer_id int primary key, customer_name varchar(100), email varchar(100), age int)

-- Step 2: Insert some records
insert into customers values (1, 'Alice', 'alice@example.com', 25)
insert into customers values (2, 'Bob', 'bob@example.com', 30)
insert into customers values (3, 'Charlie', 'charlie@example.com', 28)
insert into customers values (4, 'Diana', 'diana@example.com', 35)

-- Step 3: Query the data
select * from customers

-- Step 4: Query with conditions
select customer_name, age from customers where age > 28

-- Step 5: Query with aggregation
select avg(age) from customers

-- Step 6: Query with ordering
select * from customers order by age desc

-- Step 7: Update a record
update customers set age = 26 where customer_id = 1

-- Step 8: Delete a record
delete from customers where customer_id = 4

-- Step 9: Final query
select * from customers
```

---

## Notes

1. **String values** must be enclosed in single quotes: `'John Doe'`
2. **Table and column names** are case-sensitive identifiers
3. **Primary key** constraint can be specified after the data type
4. **Data types supported**: `varchar(size)`, `int`, `double`, `ipv4`, `interval`
5. **Mathematical operators**: `+`, `-`, `*`, `/`
6. **Comparison operators**: `=`, `!=`, `<`, `>`, `<=`, `>=`
7. **Logical operators**: `AND`, `OR`
8. **Aggregate functions**: `SUM`, `AVG`, `MAX`, `MIN`, `COUNT`
9. **Each query must end with a newline** (press Enter after typing the query)

---

## Tips

- Always end your query with a newline (press Enter)
- String values must be in single quotes: `'value'`
- Use `*` to select all columns
- Aggregate functions work with `GROUP BY` for grouping results
- Use `ORDER BY` with `ASC` (default) or `DESC` for sorting
- Use `LIMIT` to restrict the number of results
