This section outlines details about the design and functionality of the backend instructor website.

# Backend Instructor Website
The instructor website is a platform for instructors to track student projects and create project outlines for various courses.

Here's a link to the website: [**Project Maestro Instructor Portal**](https://maestroapp.azurewebsites.net/index.php)

---

## Landing Page
The landing page contains two buttons i.e. login and sign up that redirect to the login and register page respectively.

![](https://media.discordapp.net/attachments/818608826252132352/830912643572826112/Screenshot_45.png)
> _Figure 1. Landing Page_

### Functionality

#### Login Button
When users click on the _Login_ button, it will redirect them to the [_Login_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#login-page) page.

#### Sign Up Button
When users click on the _Sign Up_ button, it will redirect them to the [_Sign Up_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#sign-up-page) page.

---

## Login Page
The login page also shows a form that includes the email address and password, required to access the app.

![](https://media.discordapp.net/attachments/818608826252132352/830913063040974929/Screenshot_46.png)
> _Figure 2. Login Page_

### Functionality

#### Login Button
When users click on the _Login_ button, it will first validate their email and password input. 
If the email and password are correct, the users will be redirected to the [_Home_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#home-page) page.

---

## Sign Up Page
This section outlines the _Sign Up_ page.

![](https://media.discordapp.net/attachments/818608826252132352/830914396162097172/Screenshot_48.png)
> _Figure 3. Sign Up Page_

### Functionality

#### Sign Up Button
When users click on the _Sign Up_ button, it will first validate their email, password, first name, and last name. The password must be at least six characters, contain at least one uppercase letter, contain at least one number, and contain at least one special character/symbol. If all input fields are valid, a new account is created and the user is redirected to the [_Login_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#login-page) page.

---

## Home Page
The home page includes two buttons i.e. create course and view course.

![](https://media.discordapp.net/attachments/818608826252132352/830913497122340884/Screenshot_47.png)
> _Figure 4. Home Page_

### Functionality

#### Create Course Button
When users click on the _Create Course_ button, it will redirect them to the [_Create Course_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#add-students-to-project-page) page.

#### View Courses Button
When users click on the _View Courses_ button, it will redirect them to the [_View Courses_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#add-students-to-project-page) page.

---

## Create Course Page
The create course page includes a form that further includes course details that should be filled by the instructor to create a course. Course details include:
* Course Id
* Course Name
* Course Term
* Instructor Id

![](https://media.discordapp.net/attachments/818608826252132352/830914890591633458/Screenshot_49.png)
> _Figure 5. Create Course page_

### Functionality

#### Create Button
This button will create an entry using the data from the form.

---

## View Courses Page
The view courses page shows a list of all the courses added by the instructors. This also includes add students, view projects and delete course button that will redirect to add students page, view projects page and delete course page respectively.

![](https://media.discordapp.net/attachments/809560642959704125/830916928351764500/Screenshot_50.png)
> _Figure 6. View Courses page_

### Functionality

#### Add Students Button
When users click on _Add Students_ button, it will redirect them to the [_Add Students_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#add-students-to-project-page) page.

#### View Projects Button
When users click on the _View Projects_ button, it will redirect them to the [_View Project_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#view-project-page) Outlines.

#### Delete Button
The delete button deletes the corresponding entry.

---

## Add Students Page
This section outlines the _Add Students_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830919070324359258/Screenshot_52.png)
> _Figure 7. Add Students Page_

### Functionality

#### Add Button
This button adds students to the corresponding course.

---

## View Project Outlines Page
This section outlines the _View Projects_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830919906622963753/Screenshot_53.png)
> _Figure 8. View Project Outlines Page_

### Functionality

#### View Details Button
When users click the _View Details_ button, they will be redirected to [_Project Outline Details_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#project-goals-page) page.

#### Create Project Outline Button
When users click the _Create Project Outline_ button, they will be redirected to the [_Create Project Outline_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#project-goals-page) page.

---

## Create Project Outline Page
This section outlines the _Create Project Outline_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830920496634658876/Screenshot_54.png)
> _Figure 9. Create Project Outline Page_

### Functionality

#### Create Button
Creates a new project outline using the form data, the new outline gets added to view project outlines page.

---

## Project Outline Details Page
This section outlines the _Project Outline Details_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830922985854205962/Screenshot_55.png)
> _Figure 10. Project Outline Details Page_

### Functionality

#### View Project Button
When users click _View Project_ button, they will be redirect to the [_View Project_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#project-goals-page) Page.

---

## View Project Page
This section outlines the _View Project_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830924004582752286/Screenshot_57.png)
> _Figure 11.  View Project Page_

### Functionality

#### Add Members Button
When users click the _Add Members_ button, they will be redirected to [_Add Students to Project_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#add-students-to-project-page) page.

#### View Goals Button
When users click the _View Goals_ button, they will be redirected to [_Project Goals_](https://github.com/medhatelmasry/Project-Maestro/wiki/Backend-Instructor-Website#project-goals-page) page.

---

## Add Students to Project Page
This section outlines the _Add Students_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830924395370381322/Screenshot_58.png)
> _Figure 12.  Add Students to Project Page_

### Functionality

#### Add Button
This button adds students to corresponding project.

---

## Project Goals Page
This section outlines the _Project Goals_ page.

![](https://media.discordapp.net/attachments/809560642959704125/830924789165195294/Screenshot_59.png)
> _Figure 13. Project Goals Page_

### Functionality
This page displays the project goals.