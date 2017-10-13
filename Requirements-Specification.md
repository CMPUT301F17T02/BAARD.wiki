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
| Basic Flow | <ol><li>Participant presses “create new habit” button</li><li>System prompts user to enter information such as title, reason, date to start, plan for what days of the week the habit should regularly occur. </li><li>Participant enters in corresponding information about the habit.</li><li>Participant presses save.</li><li>Habit is saved to database.</li></ol>|
| Exceptions | 4. If participant fails to meet the constraints for the information entered.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.1 System displays error.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2. System returns to step 3.<br>5. If habit fails to save to database.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1 System displays error.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2 System terminates the use case |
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
| Basic Flow | <ol><li>System prompts participant to make sure the habit wants to be erased. </li><li>Participant presses “yes”</li><li>Habit is removed from database</li></ol>|
| Exceptions | 3. If Participant presses “no”<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1 System terminates use case<br>4. If habit fails to remove from database.<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.1. System displays error<br> 
 &nbsp;&nbsp;&nbps;&nbsp;&nbsp;4.2 System terminates use case.  |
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
| Basic Flow | <ol> <li>Participant presses “edit” button</li> <li>System lists the details of habit  </li> <li>Participant edits various fields of the habit</li> <li>Participant presses “save” button</li> <li>Habit is saved in the database</li></ol> |
| Exceptions | 2. If system fails to bring up data to edit <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. System displays error message<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2. System goes back to previous screen<br> 5. If system fails to save edited record to the database<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1. System displays error message<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2. System goes back to previous screen |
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
| Basic Flow | <ol><li>Participant presses “view” button </li> <li>System lists the details of the habit</li> <li>Participant views records with habit event details, statistical view, and add habit event button. --> a) User hits add new habit event button, takes them to add new habit event page (continued in use case 6)</li> <li>Participant views record</li> <li>Participant exits view screen</li> </ol> |
| Exceptions |  2. If system fails to bring up data to view<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1 System displays error message<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2 System goes back to previous screen|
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
| Basic Flow | <ol><li>Participant selects “today’s habits”</li> <li>System lists all the habits that should be completed today.</li> <li>Participant exits view screen</li> </ol> |
| Exceptions |  1. If system fails to bring up data to view <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2. System goes back to previous screen|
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
| Basic Flow | <ol><li>Participant selects “add new habit event”</li><li>System prompts participant to fill required information</li><li>Participant selects type of habit from dropdown of options</li><li>Participant can add date/time completed and optional comment</li><li>Participant can add optional current location</li<li>Participant can add optional photograph</li><li>Participant presses “save”</li></ol> |
| Exceptions |  2. If system fails to bring up habits to select<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2. System goes back to previous screen<br>4. If system fails to retrieve current GPS location<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2. System goes back to previous screen<br>5. If system fails to save habit event in database<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2. System goes back to previous screen<br>6. If photograph is larger than 65536 bytes<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2. System returns to step 5|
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
| Preconditions | The type of habit and habit event exists and the habit has to be viewed.|
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ol><li>Participant selects a habit event and presses "delete"</li><li>Habit event is deleted from database</li></ol> |
| Exceptions |  2. If system fails to delete habit from database<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. System displays error message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2. System goes back to previous screen<br>|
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
| Basic Flow | <ol><li>Participant views habit type and list of habit events</li><li>Participant selects a habit event</li><li>Participant can view the specific habit event and all of its details</li><li>Participant exits</li></ol> |
| Exceptions |  1. Fails to bring up habits<br>2. Fails to bring up details of habits from database<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. System goes back to previous screen|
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
| Basic Flow | <ol><li>Participant views habit type and list of habit events</li><li>Participant selects a habit event and presses "edit"</li><li>Participant can edit the date, comment, picture, and event location for the habit event</li><li>Participant presses "save"</li></ol> |
| Exceptions |  1. Fails to bring up habits<br>2. Fails to bring up details of habits from database<br>3. Fail to get current location if adding in that way<br>4. Database is unable to save the changes made to habit event|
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
| Basic Flow | <ol><li>Participant selects "sign up"</li><li>Participant enters name, username, email and password </li><li>New user profile is added to the database and participant is automatically signed in</li></ol> |
| Exceptions |  2. Username and/or email already exists in database. Participant is asked to come up with a new username and/or email. <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. Email entered is invalid. Participant is asked to enter a valid email address.<br>3. Database unable to add new user profile. <br>4. Database is unable to save the changes made to habit event|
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
| Basic Flow | <ol><li>Participant enters in their username and password</li><li>Participant selects "sign in" </li><li>Participant can access app features with personal account details</li></ol> |
| Exceptions |  3. Unable to sign user into account|
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
