# EXPERIMENT 7
# PL/SQL – VARIABLES, CONTROL STRUCTURES AND LOOPS

## AIM

To write and execute simple PL/SQL programs using variables, loops, and conditional statements.

## THEORY

PL/SQL stands for Procedural Language extensions to Structured Query Language (SQL). It is a combination of SQL along with the procedural features of programming languages.

**Syntax:**

```sql
DECLARE
    -- Declarations section
BEGIN
    -- Executable commands
EXCEPTION
    -- Exception handling
END;
/
```

**Basic Components of PL/SQL Block:**

1. **DECLARE:** Section used to declare variables and constants.
2. **BEGIN:** Execution section that contains PL/SQL statements.
3. **EXCEPTION:** Handles errors or exceptions that occur in the program.
4. **END:** Marks the end of the PL/SQL block.

---

## 1. GREATEST OF TWO NUMBERS

**Question:** Write a PL/SQL program to find the greatest of two numbers.

**Algorithm / Steps:**

1. Declare two numeric variables.
2. Get values from the user.
3. Use an IF statement to compare the values.
4. Display the greater number using DBMS_OUTPUT.PUT_LINE.

**Program:**

```sql
DECLARE
    a NUMBER := &a;
    b NUMBER := &b;
BEGIN
    IF a > b THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || a);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || b);
    END IF;
END;
/
```

**Sample Input:**

a = 50
b = 80

**Output:**

Greater number is: 80

---

## 2. SUM OF FIRST N NATURAL NUMBERS

**Question:** Write a PL/SQL program to calculate the sum of first N natural numbers.

**Algorithm / Steps:**

1. Declare a variable n and get its value from the user.
2. Initialize sum to 0 and i to 1.
3. Use a WHILE loop to add numbers from 1 to n.
4. Display the final sum.

**Program:**

```sql
DECLARE
    n NUMBER := &n;
    i NUMBER := 1;
    s NUMBER := 0;
BEGIN
    WHILE i <= n LOOP
        s := s + i;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Sum is: ' || s);
END;
/
```

**Sample Input:**

n = 10

**Output:**

Sum is: 55

---

## 3. GENERATE FIBONACCI SERIES

**Question:** Write a PL/SQL program to generate the Fibonacci series.

**Algorithm / Steps:**

1. Declare variables a, b, c, n and i.
2. Initialize a = 0 and b = 1.
3. Get the number of terms from the user.
4. Use a WHILE loop to generate the next terms using c = a + b.
5. Display the Fibonacci series.

**Program:**

```sql
DECLARE
    a NUMBER := 0;
    b NUMBER := 1;
    c NUMBER;
    n NUMBER := &n;
    i NUMBER := 1;
BEGIN
    WHILE i <= n LOOP
        IF i = n THEN
            DBMS_OUTPUT.PUT(a);
        ELSE
            DBMS_OUTPUT.PUT(a || ', ');
        END IF;

        c := a + b;
        a := b;
        b := c;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.NEW_LINE;
END;
/
```

**Sample Input:**

n = 7

**Output:**

0, 1, 1, 2, 3, 5, 8

---

## 4. REVERSE A NUMBER

**Question:** Write a PL/SQL program to display a number in reverse order.

**Algorithm / Steps:**

1. Declare variables n and r.
2. Get a number from the user.
3. Use MOD to extract the last digit.
4. Use TRUNC to remove the last digit.
5. Repeat the process using a WHILE loop.
6. Display the reversed number.

**Program:**

```sql
DECLARE
    n NUMBER := &n;
    r NUMBER := 0;
BEGIN
    WHILE n > 0 LOOP
        r := r * 10 + MOD(n, 10);
        n := TRUNC(n / 10);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Reversed number is: ' || r);
END;
/
```

**Sample Input:**

n = 1535

**Output:**

Reversed number is: 5351

---

## 5. LARGEST OF THREE NUMBERS

**Question:** Write a PL/SQL program to find the largest of three numbers.

**Algorithm / Steps:**

1. Declare three numeric variables a, b and c.
2. Get values from the user.
3. Use IF-ELSIF-ELSE conditions to compare the three numbers.
4. Display the largest number.

**Program:**

```sql
DECLARE
    a NUMBER := &a;
    b NUMBER := &b;
    c NUMBER := &c;
BEGIN
    IF a >= b AND a >= c THEN
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || a);
    ELSIF b >= c THEN
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || b);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || c);
    END IF;
END;
/
```

**Sample Input:**

a = 10
b = 9
c = 15

**Output:**

Largest number is: 15

---

## RESULT

Thus, the PL/SQL programs using variables, conditional statements and loops were successfully written and executed using Oracle SQL Worksheet.
