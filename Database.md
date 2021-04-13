This page will house information about the database design and schema of Project Maestro.

# Database Design
This section outlines the database design of Project Maestro.

![Schema](https://i.imgur.com/AlW4U2d.png)
> _Figure 1. Current database schema_

---

## Tables & Schemas
This section outlines each table in the database of Project Maestro and its schema.

---

### User
This section outlines the _Users_ table. It has UserId(Unique), UserEmail, UserPassword, UserFName, UserLName. The primary key for this table is UserID

![User](https://i.imgur.com/IQm2vo3.png)
> _Figure 2. User table_

---

### Instructor
This section outlines the _Instructor_ table. It has InstructorId(Unique), UserId. The primary key for this table is InstructorId and foreign key is UserId which is coming from User table.

![Instructor](https://i.imgur.com/sLXyylg.png)
> _Figure 3. Instructor table_

---

### Student
This section outlines the _Student_ table. It has StudentId(Unique), UserId, StudentSet. The primary key for this table is StudentId and foreign key is UserId which is coming from User table.

![Student](https://i.imgur.com/Ng1xgiP.png)
> _Figure 4. Student table_

---

### Project Member
This section outlines the _Project Member_ table. It has ProjectMemberId(Unique), ProjectId, UserId.The primary key for this table is ProjectMemberId and foreign keys are UserId and ProjectId which are coming from User table and Project Table respectively.

![Project Member](https://i.imgur.com/p7S7qai.png)
> _Figure 5. Project Member table_

---

### Course List
This section outlines the _Course List_ table. It has CourseListId(Unique), CourseId, UserID. The primary key for this table is CourseListId and foreign keys are UserId and CourseId which are coming from User table and Course table respectively.

![Course List](https://i.imgur.com/369PAYn.png)
> _Figure 6. Course List table_

---

### Course
This section outlines the _Course_ table. It has CourseID(Unique), CourseName, CourseTerm, InstructorId.The primary key for this table is CourseId and foreign key is InstructorId which is coming from Instructor table.

![Course](https://i.imgur.com/FcH2iaq.png)
> _Figure 7. Course table_

---

### Project Outline
This section outlines the _Project Outline_ table. It has ProjectOutlineId(Unique), CourseId, ProjectOutlineName, ProjectOutlineReq, ProjectOutlineStart, ProjectOutlineEnd.The primary key for this table is ProjectOutlineId and foreign key is CourseId which is coming from Course table.

![Project Outline](https://i.imgur.com/FIl4QL2.png)
> _Figure 8. Project Outline table_

---

### Project
This section outlines the _Project_ table. It has ProjectId(Unique), ProjectName, ProjectDesc, ProjectOutlineId.The primary key for this table is ProjectId and foreign key is ProjectOutlineID which is coming from ProjectOutline table.

![Project](https://i.imgur.com/BXN44pR.png)
> _Figure 9. Project table_

---

### Goal
This section outlines the _Goal_ table. It has GoalId(Unique), ProjectId, GoalDesc, GoalStart, GoalEnd.The primary key for this table is GoalId and foreign key is ProjectId which is coming from Project table.

![Goal](https://i.imgur.com/5TGD7mr.png)
> _Figure 10. Goal table_

---

## Sample Data
This section includes sample data for each table in the database for Project Maestro.
 
**User Table**
| UserId    | UserEmail               | UserPassword| UserFName | UserLName |
| --------- |:-----------------------:|:-----------:|:---------:|----------:|
|1          | BobBuilder@gmail.com    |*******      |Bob        |Builder    |
|2          | GalvinKlein@hotmail.com |********     |Galvin     |Klein      |
|3          | jeff@my.bcit.ca         |************ |Jeff       |Harrison   |

**Instructor Table**
|InstructorId | UserId |
|------------ |-------:|
|A233648764   |1       |
|A083746746   |2       |
|A236254643   |3       |

**Student Table**
|StudentId  |UserId|StudentSet|
|-----------|:----:|---------:|
|A08738727  |1     |D         |
|A23425634  |2     |S         |
|A2126367   |3     |M         |

**ProjectMember Table**
|ProjectMemberID |ProjectId | UserId |
|----------------|:--------:|-------:|
|A123949349      |1         |1       |
|A238984893      |2         |2       |
|A293230939      |3         |3       |

**CourseList Table**
|CourseListId    |CourseId  |UserId  |
|----------------|:--------:|-------:|
|1               |Comp 3795 |1       |
|2               |A23734    |2       |
|3               |M24834    |3       |

**Course Table**
|CourseId    |CourseName                       |CourseTerm |InstructorId|
|------------|:-------------------------------:|----------:|-----------:|
|Comp 3975   |Server Side Scripting            |2          |A123949349  |
|Comp 3717   |Android                          |4          |A238984893  |
|Comp 3522   |Object Oriented Programming      |3          |A293230939  |

**ProjectOutline Table**
|ProjectOutlineId |CourseId     |ProjectOutlineName  |ProjectOutlineReq                                 |ProjectOutlineStart |ProjectOutlineEnd |
|-----------------|:-----------:|:------------------:|:------------------------------------------------:|:------------------:|-----------------:|
|1                |Comp3975     |Assignment 1        |Create a PHP-React app displaying list of students|2021-03-28          |2021-04-04        |
|2                |Comp 3717    |Assignment 1        |Create a nav drawer showing all the continents    |2021-04-05          |2021-04-09        |
|3                |Comp 3522    |Assignment 1        |Create FAM using OOP principles                   |2021-02-21          |2021-03-12        |

**Project Table**
|ProjectId    |ProjectName      |ProjectDesc                        |ProjectOutlineId|
|-------------|:---------------:|:---------------------------------:|---------------:|
|P1           |Project Maestro  |Students and Instructors App       |1               |
|P2           |Get Out Explorer |Travel app                         |2               |
|P3           |FAM              |Create FAM using OOP principles    |3               |

**Goal Table**
|GoalId       |ProjectId    |GoalDesc                                |GoalStart     |GoalEnd     |
|-------------|:-----------:|:--------------------------------------:|:------------:|-----------:|
|G1           |P1           |Code Rest API backend for front end team|2021-03-21    |2021-03-22  | 
|G2           |P2           |Code UI for Hello Fresh                 |2021-04-01    |2021-04-02  |
|G3           |P3           |Code UI for FAM                         |2021-04-09    |2021-04-10  |