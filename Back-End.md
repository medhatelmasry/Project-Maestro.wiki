This page will house information about the back-end of Project Maestro.

# Database Design
This section outlines the database design of Project Maestro.



## Tables & Schemas
This section outlines each table in the database of Project Maestro and its schema.

Users (
    id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    firstname VARCHAR(50),
    lastname VARCHAR(50),
    username VARCHAR(50),
    password VARCHAR(50),
    userrole VARCHAR(50)
)

Project (
    ProjectId INTEGER NOT NULL PRIMARY KEY  AUTOINCREMENT,
    ProjectName VARCHAR(80),
    CourseId INTEGER,
    TeamId INTEGER,
    FOREIGN KEY (CourseId) REFERENCES Course(CourseId),
    FOREIGN KEY (TeamId)  REFERENCES Team(TeamId)
)

Goal (
    GoalId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    GoalDesc VARCHAR(80),
    GoalStart VARCHAR(80),
    GoalEnd VARCHAR(80)
)

Team (
    TeamId INTEGER NOT NULL PRIMARY KEY    AUTOINCREMENT,
    TeamName VARCHAR(80),
    StudentId INTEGER,
    ProjectId INTEGER,
    GoalId INTEGER,
    FOREIGN KEY (ProjectId) REFERENCES Project(ProjectId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId),
    FOREIGN KEY (GoalId) REFERENCES Goal(GoalId) 
)

Course (
    CourseId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    CourseName VARCHAR(80),
    InstructorId INTEGER,
    StudentId INTEGER,
    Term VARCHAR(80),
    FOREIGN KEY (InstructorId) REFERENCES Instructor(InstructorId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId)
)

Student (
    StudentId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    FName VARCHAR(80),
    LName VARCHAR(80),
    StudentSet VARCHAR(80),
    StudentEmail VARCHAR(80),
    StudentPassword VARCHAR(80),
    CourseId INTEGER,
    ProjectId INTEGER,
    FOREIGN KEY (ProjectId) REFERENCES Project(ProjectId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId)
)

Instructor (
   InstructorId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
   FName VARCHAR(80),
   LName VARCHAR(80),
   InstructorEmail VARCHAR(80),
   InstructorPassword VARCHAR(80),
   CourseId INTEGER,
   FOREIGN KEY (CourseId) REFERENCES Course(CourseId)
)



### Users
This section outlines the _Users_ table.

Users (
    id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    firstname VARCHAR(50),
    lastname VARCHAR(50),
    username VARCHAR(50),
    password VARCHAR(50),
    userrole VARCHAR(50)
)

### Project
This section outlines the _Project_ table.

Project (
    ProjectId INTEGER NOT NULL PRIMARY KEY  AUTOINCREMENT,
    ProjectName VARCHAR(80),
    CourseId INTEGER,
    TeamId INTEGER,
    FOREIGN KEY (CourseId) REFERENCES Course(CourseId),
    FOREIGN KEY (TeamId)  REFERENCES Team(TeamId)
)

### Goal
This section outlines the _Goal_ table.

Goal (
    GoalId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    GoalDesc VARCHAR(80),
    GoalStart VARCHAR(80),
    GoalEnd VARCHAR(80)
)

### Team
This section outlines the _Team_ table.

Team (
    TeamId INTEGER NOT NULL PRIMARY KEY    AUTOINCREMENT,
    TeamName VARCHAR(80),
    StudentId INTEGER,
    ProjectId INTEGER,
    GoalId INTEGER,
    FOREIGN KEY (ProjectId) REFERENCES Project(ProjectId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId),
    FOREIGN KEY (GoalId) REFERENCES Goal(GoalId) 
)

### Course
This section outlines the _Course_ table.

Course (
    CourseId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    CourseName VARCHAR(80),
    InstructorId INTEGER,
    StudentId INTEGER,
    Term VARCHAR(80),
    FOREIGN KEY (InstructorId) REFERENCES Instructor(InstructorId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId)
)

### Student
This section outlines the _Student_ table.

Student (
    StudentId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    FName VARCHAR(80),
    LName VARCHAR(80),
    StudentSet VARCHAR(80),
    StudentEmail VARCHAR(80),
    StudentPassword VARCHAR(80),
    CourseId INTEGER,
    ProjectId INTEGER,
    FOREIGN KEY (ProjectId) REFERENCES Project(ProjectId),
    FOREIGN KEY (StudentId) REFERENCES Student(StudentId)
)

### Instructor
This section outlines the _Instructor_ table.

Instructor (
   InstructorId INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
   FName VARCHAR(80),
   LName VARCHAR(80),
   InstructorEmail VARCHAR(80),
   InstructorPassword VARCHAR(80),
   CourseId INTEGER,
   FOREIGN KEY (CourseId) REFERENCES Course(CourseId)
)

## Sample Data
This section includes sample data for each table in the database for Project Maestro.