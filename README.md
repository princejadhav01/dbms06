# dbms06
Write a Stored Procedure namely proc_Grade for the categorization of student.
If marks scored by students in examination is <=1500 and marks>=990 then student will
be placed in distinction category if marks scored are between 989 and 900 category is first
class, if marks 899 and 825 category is Higher Second Class.
Stud_Marks(name, total_marks)
Result(Roll,Name, Class)



mysql> CREATE TABLE Stud_Marks(name VARCHAR(50), total_marks INT);
Query OK, 0 rows affected (0.07 sec)

mysql> CREATE TABLE Result(name VARCHAR(50), class VARCHAR(50));
Query OK, 0 rows affected (0.07 sec)

mysql> DELIMITER $$
mysql>
mysql> CREATE PROCEDURE proc_Grade()
    -> BEGIN
    ->   INSERT INTO Result(name, class)
    ->   SELECT name,
    ->     IF(total_marks BETWEEN 990 AND 1500, 'Distinction',
    ->       IF(total_marks BETWEEN 900 AND 989, 'First Class',
    ->         IF(total_marks BETWEEN 825 AND 899, 'Higher Second Class',
    ->           'Fail')))
    ->   FROM Stud_Marks;
    -> END $$
Query OK, 0 rows affected (0.01 sec)

mysql> DELIMITER ;
mysql>
mysql> -- Example data
mysql> INSERT INTO Stud_Marks VALUES
    -> ('Amit', 1200),
    -> ('Ravi', 950),
    -> ('Sneha', 870),
    -> ('Meera', 800);
Query OK, 4 rows affected (0.01 sec)
Records: 4  Duplicates: 0  Warnings: 0

mysql> CALL proc_Grade();
Query OK, 4 rows affected (0.01 sec)

mysql> SELECT * FROM Result;
