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
This section outlines the _Users_ table. It has UserId(Unique), UserEmail, UserPassword, UserFName, UserLName.

![User](https://i.imgur.com/IQm2vo3.png)
> _Figure 2. User table_

---

### Instructor
This section outlines the _Instructor_ table. It has InstructorId(Unique), UserId.

![Instructor](https://i.imgur.com/sLXyylg.png)
> _Figure 3. Instructor table_

---

### Student
This section outlines the _Student_ table. It has StudentId(Unique), UserId, StudentSet 

![Student](https://i.imgur.com/Ng1xgiP.png)
> _Figure 4. Student table_

---

### Project Member
This section outlines the _Project Member_ table. It has ProjectMemberId(Unique), ProjectId, UserId.

![Project Member](https://i.imgur.com/p7S7qai.png)
> _Figure 5. Project Member table_

---

### Course List
This section outlines the _Course List_ table. It has CourseListId(Unique), CourseId, UserID.

![Course List](https://i.imgur.com/369PAYn.png)
> _Figure 6. Course List table_

---

### Course
This section outlines the _Course_ table. It has CourseID(Unique), CourseName, CourseTerm, InstructorId.

![Course](https://i.imgur.com/FcH2iaq.png)
> _Figure 7. Course table_

---

### Project Outline
This section outlines the _Project Outline_ table. It has ProjectOutlineId(Unique), CourseId, ProjectOutlineName, ProjectOutlineReq, ProjectOutlineStart, ProjectOutlineEnd.

![Project Outline](https://i.imgur.com/FIl4QL2.png)
> _Figure 8. Project Outline table_

---

### Project
This section outlines the _Project_ table. It has ProjectId(Unique), ProjectName, ProjectDesc, ProjectOutlineId.

![Project](https://i.imgur.com/BXN44pR.png)
> _Figure 9. Project table_

---

### Goal
This section outlines the _Goal_ table. It has GoalId(Unique), ProjectId, GoalDesc, GoalStart, GoalEnd.

![Goal](https://i.imgur.com/5TGD7mr.png)
> _Figure 10. Goal table_

---

## Sample Data
This section includes sample data for each table in the database for Project Maestro.
 
User Table
| UserId    | UserEmail               | UserPassword| UserFName | UserLName |
| --------- |:-----------------------:|:-----------:|:---------:|----------:|
|1          | BobBuilder@gmail.com    |*******      |Bob        |Builder    |
|2          | GalvinKlein@hotmail.com |********     |Galvin     |Klein      |
|3          | jeff@my.bcit.ca         |************ |Jeff       |Harrison   |

Instructor Table

|InstructorId | UserId |
|------------ |-------:|
|A233648764   |1       |
|A083746746   |2       |
|A236254643   |3       |

Student Table 
|StudentId  |UserId|StudentSet|
|-----------|:----:|---------:|
|A08738727  |1     |D         |
|A23425634  |2     |S         |
|A2126367   |3     |M         |

ProjectMember Table 
|ProjectMemberID |ProjectId | UserId |
|----------------|:--------:|-------:|
|A123949349      |1         |1       |
|A238984893      |2         |2       |
|A293230939      |3         |3       |

CourseList Table 
|CourseListId    |CourseId  |UserId  |
|----------------|:--------:|-------:|
|1               |C16536    |1       |
|2               |A23734    |2       |
|3               |M24834    |3       |

Course Table 
|CourseId    |CourseName          |CourseTerm |InstructorId|
|------------|:------------------:|----------:|-----------:|
|C16536      |Comp Architecture   |2          |A123949349  |
|C23734      |Comp Laws           |4          |A238984893  |
|M24834      |Discrete Math       |3          |A293230939  |
