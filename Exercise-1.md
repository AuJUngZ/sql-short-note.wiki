## This is a short note for database course

### Dataset for exercise 1
| ID | Name    | Age | Gender | Course  |
|----|---------|-----|--------|---------|
| 1  | Alice   | 20  | Female | Math    |
| 2  | Bob     | 22  | Male   | History |
| 3  | Charlie | 19  | Male   | Science |
| 4  | David   | 21  | Male   | Math    |
| 5  | Emily   | 20  | Female | Science |
| 6  | Fiona   | 23  | Female | History |
| 7  | George  | 19  | Male   | Math    |
| 8  | Helen   | 22  | Female | History |
| 9  | Ian     | 21  | Male   | Science |
| 10 | Jessica | 20  | Female | Math    |

**code for creating the table**
```sql 
create table Students (
    Id integer primary key autoincrement,
    Name text not null,
    Age integer not null,
    Gender text not null,
    Course tect not null
);
```
**code for insert data**
```sql
INSERT INTO Students (Name, Age, Gender, Course) VALUES
  ('Alice', 20, 'Female', 'Math'),
  ('Bob', 22, 'Male', 'History'),
  ('Charlie', 19, 'Male', 'Science'),
  ('David', 21, 'Male', 'Math'),
  ('Emily', 20, 'Female', 'Science'),
  ('Fiona', 23, 'Female', 'History'),
  ('George', 19, 'Male', 'Math'),
  ('Helen', 22, 'Female', 'History'),
  ('Ian', 21, 'Male', 'Science'),
  ('Jessica', 20, 'Female', 'Math');
```

### question for exercise 1
* Retrieve the names of all female students who are enrolled in the Math course.
```sql
SELECT * from Students s where Gender = 'Female' AND Course = 'Math';
```
* Find the oldest student in the dataset.
```sql
1.
select MAX(Age), Name from Students s;

2.
select * from Students s order by Age DESC limit 0,1;
```
* Calculate the average age of female students.
```sql
1.
select AVG(Age) as 'AVG OF Female' from Students s WHERE Gender = 'Female';

2.
SELECT SUM(Age) / COUNT(*) from Students s WHERE Gender = 'Female';
```
* List the names of students who are enrolled in the same course as Bob.
```sql
1.
select Name from Students s where Course = (select Course from Students s where Name = 'Bob')AND Name != 'Bob';

2.
select s.Name from Students s left join Students s2 on s2.Name  = 'Bob' where s.Course = s2.Course AND s.Name != 'Bob'; -- join come before where
```
* Count how many male students are older than 21.
```sql
select COUNT(*), Name  from Students s WHERE Gender = 'Male' AND Age > 21;
```
* List the courses that have more than two students enrolled.
```sql
select COUNT() as count, Course  from Students s Group by Course
having count > 2;
```
* Calculate the age difference between the youngest and oldest students.
```sql
select MAX(age) - MIN(age) from Students s ;
```
* special item to find student who age > min and age < max
```sql
select * from Students s where Age > (select MIN(Age) from Students s) AND Age < (select MAX(Age) from Students s);
```
* Retrieve the names of students whose names contain the letter 'a'.
```sql
SELECT Name from Students s WHERE Name Like '%a%';
```
* Find the number of students in each course.
```sql
select COUNT(Course), Course  from Students s Group by Course
```
* Delete the student record for 'Jessica'.
```sql
DELETE FROM Students WHERE Name = 'Jessica';
```