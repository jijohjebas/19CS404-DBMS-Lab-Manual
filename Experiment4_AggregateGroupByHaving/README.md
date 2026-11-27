# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="634" height="538" alt="image" src="https://github.com/user-attachments/assets/ac4a49e9-bd78-4e87-a511-f7fcfe105b58" />

```
SELECT
    strftime('%H', AppointmentDateTime) AS HourOfDay,
    COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY HourOfDay
ORDER BY HourOfDay;
```

**Output:**
<img width="558" height="939" alt="image" src="https://github.com/user-attachments/assets/9a221423-f985-4b56-abe8-7b870b1ec1c4" />


**Question 2**
---
<img width="930" height="487" alt="image" src="https://github.com/user-attachments/assets/13fe4059-0147-4f8b-89ad-dc642267bf92" />

```
SELECT
    Specialty,
    Gender,
    COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty, Gender
```

**Output:**
<img width="766" height="967" alt="image" src="https://github.com/user-attachments/assets/d3ca3165-de47-450b-aa0d-fb10d1fb0b0a" />


**Question 3**
---
<img width="930" height="496" alt="image" src="https://github.com/user-attachments/assets/4a35919e-4bf2-42c0-9e83-34f5f08c0d1e" />

```
select
    PatientID,
    count(*) as TotalRecords
from MedicalRecords
group by PatientID
```
**Output:**
<img width="693" height="648" alt="image" src="https://github.com/user-attachments/assets/d4296a78-99bb-48b8-9f0d-791f8369fd62" />


**Question 4**
---
<img width="521" height="424" alt="image" src="https://github.com/user-attachments/assets/baf5b917-a707-4d6c-9b06-e552d11fc559" />


```
select
    name,
    length(name) as length
from customer
order by length(name) desc
limit 1
```

**Output:**
<img width="611" height="359" alt="image" src="https://github.com/user-attachments/assets/50669d68-f4de-468b-b1ea-755cbf389942" />


**Question 5**
---
<img width="632" height="492" alt="image" src="https://github.com/user-attachments/assets/0efd5924-6cde-40e7-adc9-d7aa6d1390be" />


```
SELECT
    name AS fruit_name,
    inventory AS lowest_quantity
FROM fruits
ORDER BY inventory 
LIMIT 1;
```

**Output:**
<img width="672" height="354" alt="image" src="https://github.com/user-attachments/assets/f43dcbf0-5c8b-4e7a-8d2d-a9a64abddf84" />


**Question 6**
---
<img width="687" height="438" alt="image" src="https://github.com/user-attachments/assets/d14ecb87-92d8-4d16-ac98-5678facad872" />


```
select
    purch_amt as MAXIMUM
from orders
order by purch_amt desc
limit 1
```

**Output:**
<img width="560" height="354" alt="image" src="https://github.com/user-attachments/assets/606fdde7-229a-4f98-a63b-712ef3074cdd" />


**Question 7**
---
<img width="823" height="457" alt="image" src="https://github.com/user-attachments/assets/37e80364-ad6c-4cd4-8231-e21715686f34" />


```
select
    count(distinct salesman_id) as COUNT
from orders
```

**Output:**
<img width="508" height="355" alt="image" src="https://github.com/user-attachments/assets/982fa05e-5446-444c-9a1b-eb031af71cad" />


**Question 8**
---
<img width="1530" height="394" alt="image" src="https://github.com/user-attachments/assets/112e1664-4e4b-47ba-8652-d44df792e739" />


```
SELECT
    (age / 5) * 5 AS age_group,
    MIN(salary)
FROM customer1
GROUP BY age_group
HAVING MIN(salary) < 2000;
```

**Output:**
<img width="712" height="374" alt="image" src="https://github.com/user-attachments/assets/f9f94f17-ec8f-4f12-b225-4ca60e181488" />


**Question 9**
---
<img width="1636" height="429" alt="image" src="https://github.com/user-attachments/assets/c59fdbbb-ee7b-4375-adf5-65aa84f22b46" />


```
select
    jdate,
    MIN(workhour)
from employee1
group by jdate
```

**Output:**
<img width="715" height="454" alt="image" src="https://github.com/user-attachments/assets/887605a6-9c84-4deb-b205-3b1ba2a8297b" />

**Question 10**
---
<img width="1702" height="437" alt="image" src="https://github.com/user-attachments/assets/2d2ab47a-00a9-448c-a777-385a1b59555e" />


```
select
    category_id,
    count(product_name)
from products
group by category_id
having min(category_id) < 3
```

**Output:**



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
