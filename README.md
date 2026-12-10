# Experiment-6-Implementation-SQL-for-TCL-Commands-

## Aim
To implement Transaction Control Language (TCL) commands such as `COMMIT`, `ROLLBACK`, `SAVEPOINT`, and `ROLLBACK TO SAVEPOINT` using SQL and verify transaction operations.

## Algorithm
1. Start the program.
2. Create a database named `COLLEGE`.
3. Select the `COLLEGE` database.
4. Create the `STUDENT` table with Student ID, Name, Department, and Marks.
5. Insert student records into the table.
6. Use `COMMIT` to permanently save the inserted records.
7. Start a new transaction using `START TRANSACTION`.
8. Create a savepoint named `sp1`.
9. Insert a new student record.
10. Create another savepoint named `sp2`.
11. Update the marks of an existing student.
12. Display the records to verify the changes.
13. Use `ROLLBACK TO SAVEPOINT sp2` to undo the update.
14. Display the records and verify the rollback.
15. Use `ROLLBACK TO SAVEPOINT sp1` to undo the insertion.
16. Display the records and verify the rollback.
17. Use `COMMIT` to save the remaining transaction changes.
18. Display the final contents of the `STUDENT` table.
19. Stop the program.

## Procedure
1. Open MySQL Workbench or any SQL environment.
2. Create a new SQL query.
3. Type or paste the given TCL commands.
4. Execute the commands to create and select the `COLLEGE` database.
5. Create the `STUDENT` table with the required fields.
6. Insert the initial student records.
7. Execute `COMMIT` to save the inserted records.
8. Start a new transaction using `START TRANSACTION`.
9. Create a savepoint using `SAVEPOINT sp1`.
10. Insert a new student record and create another savepoint using `SAVEPOINT sp2`.
11. Update the marks of an existing student and display the table contents.
12. Execute `ROLLBACK TO SAVEPOINT sp2` and verify that the update is undone.
13. Execute `ROLLBACK TO SAVEPOINT sp1` and verify that the insertion is undone.
14. Execute `COMMIT` to save the remaining transaction.
15. Display the final contents using `SELECT`.
16. Observe and verify the effects of the TCL commands.

## Program

```sql
CREATE DATABASE COLLEGE;

USE COLLEGE;

CREATE TABLE STUDENT (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Department VARCHAR(30),
    Marks INT
);

INSERT INTO STUDENT VALUES (101, 'Arun', 'CSE', 85);
INSERT INTO STUDENT VALUES (102, 'Bala', 'ECE', 78);

COMMIT;

START TRANSACTION;

SAVEPOINT sp1;

INSERT INTO STUDENT VALUES (103, 'Chris', 'EEE', 90);

SAVEPOINT sp2;

UPDATE STUDENT
SET Marks = 95
WHERE Student_ID = 101;

SELECT * FROM STUDENT;

ROLLBACK TO SAVEPOINT sp2;

SELECT * FROM STUDENT;

ROLLBACK TO SAVEPOINT sp1;

SELECT * FROM STUDENT;

COMMIT;

SELECT * FROM STUDENT;
```

## Sample Output

### 1. After Initial Commit

<img width="621" height="140" alt="image" src="https://github.com/user-attachments/assets/06ecb492-015a-40db-a71b-5b38e6b038a0" />

### 2. After Insertion (Savepoint sp1)

<img width="620" height="139" alt="image" src="https://github.com/user-attachments/assets/ab8fc9d4-fa83-4b89-a63d-b8ba53ecec58" />

### 2. After Insertion (Savepoint sp2)

<img width="619" height="173" alt="image" src="https://github.com/user-attachments/assets/e6e29afe-3c9c-4b23-9251-62e1ce3890f8" />

### 3. After Updation

<img width="620" height="166" alt="image" src="https://github.com/user-attachments/assets/5f09a9d0-5d20-4d5a-9e02-c93a4a35d937" />

### 4. After ROLLBACK TO SAVEPOINT sp2

<img width="616" height="175" alt="image" src="https://github.com/user-attachments/assets/81627d23-2b81-4977-801d-71c6ce83f685" />

### 5. After ROLLBACK TO SAVEPOINT sp1

<img width="621" height="170" alt="image" src="https://github.com/user-attachments/assets/39176d3c-500c-4a08-8db1-a9a7bb024947" />

### 6. After Final COMMIT

<img width="615" height="153" alt="image" src="https://github.com/user-attachments/assets/66c35c2b-8e07-4e33-b9bb-88541312b2eb" />

## Result
Thus, the TCL commands `COMMIT`, `ROLLBACK`, `SAVEPOINT`, and `ROLLBACK TO SAVEPOINT` were successfully implemented, and the transaction operations were verified.
