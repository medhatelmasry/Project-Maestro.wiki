This section outlines details about the design and functionality of the frontend student website.

# Student Website
The student website is a platform for students to track goals for projects in various courses.

Here's the link to the website: [**Project Maestro Student Portal**](https://maestroproject.z5.web.core.windows.net/)

---

## Landing Page
When student users visit the site, they will see the _Landing_ page. On this page, users will see two buttons allowing them to either sign up for a new account or login to their account.

![](https://cdn.discordapp.com/attachments/818608826252132352/830911811490021436/unknown.png)
> _Figure 1. Figma design for the Landing page_

### Functionality

#### Login Button
When users click on the _Login_ button, it will redirect them to the [_Login_](#Login-Page) page.

#### Sign Up Button
When users click on the _Sign Up_ button, it will redirect them to the [_Sign Up_](#Sign-Up-Page) page.

---

## Login Page
On the _Login_ page, users will be asked to enter in their email and password for their account. Currently, if any incorrect credentials are entered, the user will get a warning message.

![](https://cdn.discordapp.com/attachments/818608826252132352/830911991890706442/unknown.png)
> _Figure 2. Figma design for the Login page_

### Functionality

#### Login Button
When users click on the _Login_ button, it will first validate their email and password input. If the email and password are correct, the users will be redirected to the [_Dashboard/Courses_](#Dashboard/Courses-Page) page.

---

## Sign Up Page
On the _Sign Up_ page, users will be asked to enter in an email, password, first name, and last name. All input fields must be filled out before the form can be submitted.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912122883145768/unknown.png)
> _Figure 3. Figma design for the Sign Up page_

### Functionality

#### Sign Up Button
When users click on the _Sign Up_ button, it will first validate their email, password, first name, and last name. The password must be at least six characters, contain at least one uppercase letter, contain at least one number, and contain at least one special character/symbol. If all input fields are valid, a new account is created and the user is redirected to the [_Login_](#Login-Page) page.

---

## Dashboard/Courses Page
On the _Dashboard/Courses_ page, users will a list of courses with buttons to view each individual course. Each user will only be able to see courses that they have been added to by instructors.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912237849149470/unknown.png)
> _Figure 4. Figma design for the Dashboard/Courses page_

### Functionality

#### View Course Button
When users click the _View Course_ button, it will redirect them to the [_Project Outlines_](#Project-Outlines-Page) page for the selected course.

---

## Project Outlines Page
On the _Project Outlines_ page, users will see a list of project outlines for the selected course. Each project outline will have a _View Project Outline_ button to allow them to see more details about it.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912334695497759/unknown.png)
> _Figure 5. Figma design for the Project Outlines page_

### Functionality

#### View Project Outline Button
When users click on the _View Project Outline_ button, they will be redirected to the [_View Project Outline_](#View-Project-Outline-Page) page.

---

## View Project Outline Page
On the _View Project Outlines_ page, users will see the due date for the project as well as a project description. From there, they will be able to click on the _View Your Project_ button to view their own project for this project outline.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912588593365002/unknown.png)
> _Figure 6. Figma design for the View Project Outlines page_

### Functionality

#### View Your Project Button
When a user clicks on the _View Your Project_ button, they will be redirected to one of two pages. If the user either already created a project or joined a team, they will be redirected to the [_Project Goals_](#Project-Goals-Page) page. If they have not created a project or joined a team, they will be redirected to the [_Your Project_](#Your-Project-Page) page.

---

## Your Project Page
On the _Your Project_ page, a user will be given two options. They can either create a new project or join an existing team with a project.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912701332062258/unknown.png)
> _Figure 7. Figma design for the Your Project page_

### Functionality

#### Create A Project Button
When users click on the _Create A Project_ button, they will be redirected to the _Create A Project_ page.

#### Join A Team Button
When users click on the _Join A Team_ button, they will be redirected to the [_Join Team_](#Join-Team-Page) page.

---

## Join Team Page
This section outlines the _Join Team_ page.

![](https://cdn.discordapp.com/attachments/818608826252132352/830912818030706688/unknown.png)
> _Figure 8. Figma design for the Join Team page_

### Functionality

#### Join Team Button
When users click on the _Join Team_ button, the user will join the selected team.

---

## Project Goals Page
On the _Project Goals_ page, users will be able to see a list of goals for their project. For each goal, users will be able to mark the goal as complete, edit the goal, or delete the goal. At the bottom of the list, users can also add new goals by clicking the _Add Goal_ button.

![](https://cdn.discordapp.com/attachments/818608826252132352/830913090789834852/unknown.png)
> _Figure 9. Figma design for the Project Goals page_

### Functionality

#### Complete Button
When users click on the _Complete_ button, the goal will be marked as complete.

#### Edit Button
When users click on the _Edit_ button, they will be able to edit the details about the goal.

#### Delete Button
When users click on the _Delete_ button, they will be able to delete the goal from the list.

#### Add Goal Button
When users click on the _Add Goal_ button, they will be able to add a new goal to the list.
