#  Use cases:
1. [CreateNewHabit](#use-case-1---createnewhabit)
2. [DeleteHabit](#use-case-2---deletehabit)
3. [EditHabit](#use-case-3---edithabit)
4. [ViewHabit](#use-case-4---viewhabit)
5. [ViewDailyHabit](#use-case-5---viewdailyhabits)
6. [AddNewHabitEvent](#use-case-6---addnewhabitevent)
7. [DeleteHabitEvent](#use-case-7---deletehabitevent)
8. [ViewHabitEvent](#use-case-8---viewhabitevent)
9. [EditHabitEvent](#use-case-9---edithabitevent)
10. [CreateNewUserProfile](#use-case-10---createnewuserprofile)
11. [SignIntoAccount](#use-case-11---signintoaccount)
12. [ViewHabitEventHistory](#use-case-12---viewhabiteventhistory)
13. [AskToFollow](#use-case-13---asktofollow)
14. [RespondToFollowRequest](#use-case-14---respondtofollowrequest)
15. [ViewFollowedUserHabits](#use-case-15---viewfolloweduserhabits)
16. [ViewMap](#use-case-16---viewmap)
17. [ResetPassword](#use-case-17---resetpassword)

***

## USE CASE 1 - CreateNewHabit

| Use Case Name | CreateNewHabit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Save new habit to the database |
| Trigger | Participant selects “create new habit” button |
| Preconditions | None |
| Postconditions | New habit is added to the database associated with the participant account |
| Basic Flow | <ul><li>1. System prompts user to enter information such as title, reason, date to start, plan for what days of the week the habit should regularly occur.</li><li>2. Participant enters in corresponding information about the habit.</li><li>3. Participant presses save.</li><li>4. Habit is saved to database.</li></ul> |
| Exceptions | <ul><li>4. If participant fails to meet the constraints for the information entered.<ul><li>4.1. System displays error.</li><li>4.2. System returns to step 3</li></ul></li><li>5. If habit fails to save to database.</li><ul><li>5.1. System displays error.</li><li>5.2. System terminates the use case</li></ul></li><ul> |
| Qualities | |
| Constraints| <ul><li>Date to start must be current date or future date</li><li>Title must be unique (user cannot have two “jump rope” habits)</li><li>Title must be no more than 20 characters</li><li>Habit reason must be no more than 30 characters</li><li>Participant must enter the title, habit reason and date to start</li><li>Participant must enter the days of the week that it should regularly occur</li></ul>|
| Includes | | 
| Extends | | 
| Notes | | 

***

## USE CASE 2 - DeleteHabit
| Use Case Name | DeleteHabit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit from the database |
| Trigger | Participant selects “delete” button |
| Preconditions | The habit exists in the database<br>The habit is viewed. (use case 4) |
| Postconditions | Habit is deleted from the database associated with the participant account |
| Basic Flow | <ul><li>1. System prompts participant to make sure the habit wants to be erased.</li><li>2. Participant presses "yes"</li><li>3. Habit is removed from database</li></ul>|
| Exceptions | <ul><li>3. If Participant presses "no"</li><ul><li>3.1 System terminates use case</li></ul></li><li>4. If habit fails to remove from database.<ul><li>4.1. System displays error</li><li>4.2 System terminates use case.</li></ul></li></ul>  |
| Qualities | |
| Constraints| |
| Includes | | 
| Extends | | 
| Notes | | 

***

## USE CASE 3 - EditHabit
| Use Case Name | EditHabit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Edit habit on the database |
| Trigger | Participant selects “edit” button |
| Preconditions | The habit exists in the database |
| Postconditions | Habit’s new details are saved to the database associated with the participant account |
| Basic Flow | <ul><li>1. System lists the details of habit</li><li>2. Participant edits various fields of the habit</li><li>3. Participant presses “save” button</li><li>4. Habit is saved in the database</li></ul> |
| Exceptions | <ul><li>2. If system fails to bring up data to edit<ul><li>2.1. System displays error</li><li>2.2. System terminates use case</li></ul></li><li>5. If system fails to save edited record to the database<ul><li>5.1. System displays error</li><li>5.2. System terminates use case</li></ul></li></ul> |
| Qualities | |
| Constraints|<ul><li>If there are existing habit events, the "habit start date" cannot be later than the first habit event.</li><li>Title must be unique</li><li>Title must be no more than 20 characters</li><li>Habit reason must be no more than 30 characters</li><li>Participant must enter the days of the week that it should regularly occur</li></ul>|
| Includes | | 
| Extends | | 
| Notes | Exceptions, pre and post conditions could be different depending on whether or not data is pulled from remote or local. | 

***

## USE CASE 4 - ViewHabit
| Use Case Name | ViewHabit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | View habit in the database |
| Trigger | Participant selects “view” button |
| Preconditions | The habit exists in the database |
| Postconditions | None |
| Basic Flow | <ul><li>1. System lists the details of the habit</li><li>2. Participant views records with habit event details, statistical view, and add habit event button.</li><li>3. Participant views record</li><li>4. Participant exits view screen</li></ul> |
| Exceptions | <ul><li>2. If system fails to bring up data to view<ul><li>2.1. System displays error</li><li>2.2. System goes terminates use case</li></ul></li><li>3. If user hits add new habit event button<ul><li>3.1 System goes to use case 6</li></ul></li></ul>|
| Qualities | View has a visual and statistical habit status indicator to show how closely the participant is following the plan|
| Constraints| |
| Includes | | 
| Extends | | 
| Notes |  | 

***

## USE CASE 5 - ViewDailyHabits
| Use Case Name | ViewDailyHabits |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | View habits that need to be done for the day |
| Trigger | Participant’s opens front page (or selects “today’s habits”) |
| Preconditions | Habits for the day exist in the database |
| Postconditions | None |
| Basic Flow | <ul><li>1. System lists all the habits that should be completed today.</li><li>2. Participant views all the habits that should be completed today</li><li>3. Participant exits the view screen</li></ul> |
| Exceptions | <ul><li>1. If system fails to bring up data to view<ul><li>1.1. System displays error</li><li>1.2. System terminates use case</li></ul></li></ul> |
| Qualities | |
| Constraints| Only the habits for the day are shown on this screen. |
| Includes | | 
| Extends | | 
| Notes |  | 

***

## USE CASE 6 - AddNewHabitEvent
| Use Case Name | AddNewHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Record that a habit was completed |
| Trigger | Participant selects “Add new habit event” |
| Preconditions | The type of habit exists |
| Postconditions | Database is updated with new habit event |
| Basic Flow | <ul><li>1. System prompts participant to fill required information</li><li>2. Participant selects type of habit from dropdown of options</li><li>3. Participant can add date/time completed and optional comment</li><li>4. Participant can add optional current location</li><li>5. Participant can add optional photograph</li><li>6. Participant presses “save”</li></ul> |
| Exceptions | <ul><li>2. If system fails to bring up habits to select<ul><li>2.1. System displays error</li><li>2.2. System terminates use case</li></ul></li><li>4. If system fails to retrieve current GPS location<ul><li>4.1. System displays error</li><li>4.2. System terminates use case</li></ul></li><li>5. If system fails to save habit event in database<ul><li>5.1. System displays error</li><li>5.2. System terminates use case</li></ul></li><li>6. If photograph is larger than 65536 bytes<ul><li>6.1. System displays error</li><li>6.2. System returns to step 5</li></ul></li></ul> |
| Qualities | |
| Constraints| <ul><li>Cannot create habit event day to be before habit start date</li><li>Comment can have no more than 20 characters</li><li>System administrator limits storage of image to be under 65536 bytes</li></ul> |
| Includes | | 
| Extends | | 
| Notes |  | 

***

## USE CASE 7 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 8 - ViewHabitEvent
| Use Case Name | ViewHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | View habit event and details/image |
| Trigger | Participant selects “view habit event” |
| Preconditions | The type of habit and habit event exists.|
| Postconditions | none |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***

## USE CASE 9 - EditHabitEvent
| Use Case Name | EditHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Edit habit event and details/image |
| Trigger | Participant selects “edit habit event” |
| Preconditions | The type of habit and habit event exists.|
| Postconditions | none |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul>|
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 10 - CreateNewUserProfile
| Use Case Name | CreateNewUserProfile |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Create new user profile |
| Trigger | On start, participant selects "sign up" |
| Preconditions | Not currently signed in. |
| Postconditions | User profile exists in database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 11 - SignIntoAccount
| Use Case Name | SignIntoAccount |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Participant signs into their account |
| Trigger | On start, participant selects "sign up" |
| Preconditions | Account must exist (username/email) |
| Postconditions | Participant can access account features |
| Basic Flow | <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 12 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 13 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 14 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 15 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 16 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 17 - DeleteHabitEvent
| Use Case Name | DeleteHabitEvent |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit event |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.<br>The habit event is viewed. (use case 8)|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. </li><li>2. </li><li>3. </li><li>4. </li><li>5. </li><li>6. </li></ul> |
| Exceptions |  <ul><li>2. <ul><li>2.1. </li><li>2.2. </li></ul></li><li>4. <ul><li>4.1. </li><li>4.2. </li></ul></li><li>5. <ul><li>5.1. </li><li>5.2. </li></ul></li><li>6. <ul><li>6.1. </li><li>6.2. </li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## Use
