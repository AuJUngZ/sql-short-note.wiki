### Dataset for exercise 2


#### Students table
| ID | Name    |
|----|---------|
| 1  | Alice   |
| 2  | Bob     |
| 3  | Charlie |
| 4  | David   |

#### Courses table
| ID | Course  |
|----|---------|
| 1  | Math    |
| 2  | History |
| 3  | Science |

#### Enrollments table
| StudentID | CourseID |
|-----------|----------|
| 1         | 1        |
| 2         | 2        |
| 3         | 3        |
| 4         | 1        |

**code for creating the table**
```sql
-- Create Students table
CREATE TABLE Students (
  ID INTEGER PRIMARY KEY AUTOINCREMENT,
  Name TEXT NOT NULL
);

-- Insert data into Students table
INSERT INTO Students (Name) VALUES
  ('Alice'),
  ('Bob'),
  ('Charlie'),
  ('David');

-- Create Courses table
CREATE TABLE Courses (
  ID INTEGER PRIMARY KEY,
  Course TEXT NOT NULL
);

-- Insert data into Courses table
INSERT INTO Courses (Course) VALUES
  ('Math'),
  ('History'),
  ('Science');

-- Create Enrollments table
CREATE TABLE Enrollments (
  StudentID INTEGER NOT NULL,
  CourseID INTEGER NOT NULL,
  PRIMARY KEY (StudentID, CourseID),
  FOREIGN KEY (StudentID) REFERENCES Students(ID),
  FOREIGN KEY (CourseID) REFERENCES Courses(ID)
);

-- Insert data into Enrollments table
INSERT INTO Enrollments (StudentID, CourseID) VALUES
  (1, 1),
  (2, 2),
  (3, 3),
  (4, 1);
```

### question for exercise 2
* List all students and the courses they are enrolled in: Display the student's name alongside the course(s) they are enrolled in, even if a student is not enrolled in any course.
```sql
select s.Name, c.Course  from Students s
join Enrollments e on s.ID = e.StudentID
join Courses c on e.CourseID = c.ID;
```
* List all courses and the number of students enrolled in each course: Display the course name and the count of students who are enrolled in that course.
```sql
select c.Course , COUNT(*) as count from Enrollments e 
join Courses c on e.CourseID = c.ID 
group by(e.CourseID);
```
* List all students who are not enrolled in any course: Retrieve the names of students who are not present in the "Enrollments" table.
```sql
select * from (select * from Students s left join Enrollments e on s.ID = e.StudentID) as test 
where test.StudentID is null;

select * from Students s 
left join Enrollments e on s.ID = e.StudentID 
where e.StudentID is null;

select s.Name from Students s
where s.ID NOT IN (select e.StudentID from Enrollments e);
```
* List all courses along with the names of students enrolled in each course: Display the course name and the names of students who are enrolled in that course, comma-separated.
```sql
select s.Name, c.Course from Enrollments e 
join Students s on s.ID = e.StudentID
join Courses c on c.ID = e.CourseID;
```
* List all students and the courses they are enrolled in, including students with no enrollments: Similar to the first problem, but also include students who are not enrolled in any course.
```sql
select s.Name, c.Course from Enrollments e 
right join Students s on s.ID = e.StudentID
left join Courses c on c.ID = e.CourseID;
```
* Find the course(s) with the maximum number of enrollments and the number of students enrolled: Determine the course(s) with the highest enrollment count and show the course name alongside the enrollment count.
```sql
select COUNT(*) as count, c.Course  from Enrollments e 
join Courses c on c.ID = e.CourseID
group by (e.CourseID)
ORDER by count DESC
limit 1;
```
* List all students and their enrollment status in each course (enrolled or not enrolled): Display the student's name, course name, and an indicator whether the student is enrolled in the course or not.
```sql
select s.Name,c.Course, CASE WHEN e.StudentID IS NULL THEN 'NOT' ELSE 'YES' END AS status
from Students s 
join Enrollments e on e.StudentID = s.ID
join Courses c on e.CourseID = c.ID;
```
* List all students who are enrolled in more than one course: Retrieve the names of students who are enrolled in more than one course.
```sql
select s.Name from Enrollments e
join Students s on s.ID = e.StudentID
group by e.StudentID 
HAVING COUNT(*) > 1;

select s.Name, GROUP_CONCAT(c.Course) as course_name from Enrollments e
join Students s on s.ID = e.StudentID
join Courses c on c.ID = e.CourseID 
group by e.StudentID 
HAVING COUNT(*) > 1;
```
* List all courses and the students enrolled in each course, ordered by course name: Display the course name and the names of students who are enrolled in that course, ordered by course name.
```sql
select s.Name , c.Course from Enrollments e 
join Students s on s.ID = e.StudentID
join Courses c ON c.ID  = e.CourseID
order by c.Course;
```
* Find students who are enrolled in the same courses as Bob: Retrieve the names of students who are enrolled in at least one course that Bob is enrolled in.
```sql
select Name from Enrollments e2 
join Students s on s.ID = e2.StudentID
where ( SELECT e.CourseID  from Enrollments e join Students s2 on s2.ID = e.StudentID where s2.name = 'Bob') = e2.CourseID 
AND Name != 'Bob';
```
