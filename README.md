            #WHERE Clause using in sql for filtering students:

CREATE TABLE student (
    roll_no  INT PRIMARY KEY,
    name     VARCHAR(50) NOT NULL,
    age      INT CHECK (age >= 17),
    marks    INT,
    city     VARCHAR(30)
);


INSERT INTO student VALUES
(101,'Ravi',  19, 85, 'Ranchi'),
(102,'Sita',  20, 92, 'New delhi'),
(103,'Arjun', 19, 88, 'Patna'),
(104,'Priya', 21, 78, 'Banaras'),
(105,'Kiran', 20, 75, 'Kakinada');

SELECT * FROM student;                         
SELECT name, marks FROM student;               

SELECT * FROM student WHERE marks > 80;

SELECT * FROM student WHERE city = 'Ranchi' AND age = 19;

SELECT * FROM student WHERE marks BETWEEN 70 AND 80;

SELECT * FROM student WHERE city IN ('Patna','Kakinada');
