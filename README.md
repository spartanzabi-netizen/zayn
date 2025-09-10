1. Create Students Table
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Department VARCHAR(50)
);

2. Insert values into Students
INSERT INTO Students (StudentID, Name, Age, Department) VALUES
(1, 'Amit Sharma', 20, 'Computer Science'),
(2, 'Priya Verma', 22, 'Electronics'),
(3, 'Rahul Mehta', 21, 'Mechanical'),
(4, 'Sneha Gupta', 23, 'Computer Science'),
(5, 'Vikram Singh', 20, 'Civil');

3. Create Courses Table
CREATE TABLE Courses (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(50),
    Credits INT
);

4. Insert values into Courses
INSERT INTO Courses (CourseID, CourseName, Credits) VALUES
(101, 'Database Systems', 4),
(102, 'Operating Systems', 3),
(103, 'Computer Networks', 3),
(104, 'Data Structures', 4),
(105, 'Software Engineering', 3);

 

7. Query: Get all Students
SELECT * FROM Students;

8. Query: Get all Courses with 4 Credits
SELECT CourseName FROM Courses WHERE Credits = 4;

10. Query: Count number of students in Computer Science department
SELECT Department, COUNT(*) AS StudentCount
FROM Students
WHERE Department = 'Computer Science'
GROUP BY Department;

6. Select Students Sorted by Age
SELECT * FROM Students
ORDER BY Age DESC;

 

8. Find Average Age of Students
SELECT AVG(Age) AS AverageAge FROM Students;

 
 SELECT Name, Age
FROM Students
WHERE Age BETWEEN 20 AND 22;

1. Retrieve all students from the Computer Science department
SELECT StudentID, Name, Age 
FROM Students 
WHERE Department = 'Computer Science';

2. Find courses that have more than 3 credits
SELECT CourseID, CourseName 
FROM Courses 
WHERE Credits > 3;

3. Count the number of students in each department
SELECT Department, COUNT(*) AS Total_Students 
FROM Students 
GROUP BY Department;


