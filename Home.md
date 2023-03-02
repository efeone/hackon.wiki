## Hackon

Hackon :- Frappe app to facilitate Hackathon Events

---

### Main Features

1. Supports Frappe Version 13
2. Hackon is an app to facilitate hackathon event

### Module : Hackon
### Roles :
      1. Super Admin
      2. Event Requester
      3. Host Organiser
      4. Participant
      5. Team Lead
      6. Mentor
      7. Judge

### Doctypes :
      1. Event Request
      2. Participant
      3. Team
      4. Project Template
      5. Project
      6. Task
      7. Software Tools
      8. Hackon Settings
---

### Screenshots

**1. Website Settings**

![H1](https://user-images.githubusercontent.com/95274912/222333885-3d665d4b-3adc-4424-b38a-ae69c1da861d.png)



     • Add Events to the navbar section of the website settings so that we can access the event from the website.

     • In the login page section, enter the name of the app and uncheck the signup checkbox.

![Screenshot from 2023-03-02 11-51-09](https://user-images.githubusercontent.com/95274912/222347904-dde352e7-d85a-473d-bcb9-bafd8f6e04fe.png)


---

**2 . Portal Settings**

![Screenshot from 2023-03-02 10-37-17](https://user-images.githubusercontent.com/95274912/222336455-50cbe9dd-c31f-4a50-833b-b7a1eac1c241.png)


    • Set the default role in the portal settings to Participant so that when a user signs up,the default role is Participant.

    • Website and Portal Settings are one time configurable.

---


**3 . Email Configuration**

    • Create an email account to receive email notifications.

    • To access email account go to Home > settings > email account

    • To create a new email account go to new and enter an email account with domain and also select services as email.

    • In response to the email address provided, a two-step authentication message will be sent, and you must set the app password.

    • Also enable the default outgoing checkbox as well.

    • Email accounts are one time configurable.

![image](https://user-images.githubusercontent.com/95274912/222332421-e69e77cb-33b8-42d6-bd8b-ce344c987c2d.png)

---


**4 . Holiday list**

    • Holiday List is a list which contains the dates of holidays.

    • To access holiday list go to Home > Human Resources > Leaves > Holiday list

    • To Create a new holiday list ,go to holiday list click on new enter the holiday list name and select from date and to date for holiday list.

    • Holiday lists are one time configurable.

---


**5. Company Setup**

    • In accordance with the holiday list, we must create a default holiday list in the company.

    • To do so, navigate to the company list by using the search bar and select the default holiday list that we have already created.

    • Company setup is one time configuration.

---


**6 . Super Admin (Functionalities)**

     • The hackathon will be organised by super admin. Who makes the decision on the event request

     • The default login id and password for super admin are provided.

     • Super Admin can handle all Doctypes.

     • Super admin has the ability to configure hackon settings.

---


**7 . Event Request(Functionalities)**

     • An event requester is someone who requests the super admin to organise an event at their institution.

     • The default login id and password for the event requester are provided.

     • The event requester can request a new event by logging in.

(Event Request by Event requester)
![event](https://user-images.githubusercontent.com/95274912/222354770-649d3ad1-3cd1-4923-bb61-c72708ff32c3.png)


     • The status of the request will be pending review until the super admin verifies and approves or rejects the event request.

     • For this  an action button on the right side of the tab screen is available.

     • If the super admin approves the event request, a new event corresponding to the event request will be created.

     • The event requester will become the host organiser upon approval of the event request.



---

**8 . Participant(Functionalities)**

      • A participant is someone who takes part in published events.

      • Participants who have already registered can sign in with their existing login id and password .

      • For new participant create a new account using the sign up option.

      • Participants can complete their registration by adding their basic information.


![image (4)](https://user-images.githubusercontent.com/95274912/222355291-6fd23c3d-4952-4f8e-8fa9-6a2691552f82.png)



      • In the event field, the participant can select the current event.

      • In the team field, the participant can select an existing team or create a new team.

      • If a new team is formed, the participant will become the team lead.

      • New team can be created by the create new team option

      • In the team , we can see participants in that team.

      • The current team leader can change their position by clicking the change team lead button.

---

**9 . Host Organiser(Functionalities)**

      •  A host organiser is someone who organises an event in an institution.

      •  From the team, host organisers can assign a mentor to that team using the create mentor button.

      •  From Task List, Create Template tasks that need to be used in Project Template.

      •  To create a task, go to the task list, add a new task, and enable is template check box .

      •  we can also enable is optional to add optional tasks.

      •  When we create a task, the host organiser can include software tools that must be used to complete a specific task and also the host organiser can select the response type.

      •  A software tool is a collection of tools that are used to perform various tasks. We can select multiple tools at a time.

      •  From Project Template List, Create new Project Template. Project Template is simply a collection of tasks that need to be created from Project.

      •  Host organiser can create a project for the team using the create project button in the team. Select Project Template so that a set of tasks is created against that project.

      •  These tasks can be self assigned by the participants using the assign to option on the left side of the tab screen.

![image](https://user-images.githubusercontent.com/95274912/222355854-dcb52621-81f2-41cf-be79-42c2297743e3.png)

![image](https://user-images.githubusercontent.com/95274912/222356125-10f06373-054f-42c3-bb92-7a6c52b0e615.png)


---

**10 . Mentor(Functionalities)**

      •  Mentor is the one who can verify the task done by participants.

      •  The default login id and password for the mentor are provided.

      •  After signing in, the mentor can verify and approve the task by using the action button

---

**11 . Judge(Functionalities)**

       •  The default login id and password for the judge are provided.

       •  Judges verify and provide the score for the participants.

       •  After logging in,The task can be evaluated and approved by the judge and provide the necessary task score.

---

**12 . Events**

        •  All events that have been published can be seen on the website, and a live dashboard has been set up to display team scores.









