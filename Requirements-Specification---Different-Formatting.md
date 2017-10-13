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
| Basic Flow | <ul><li>1. System prompts participant to make sure the habit event wants to be erased.</li><li>2. Participant presses “yes”</li><li>3. Habit event is removed from database</li></ul> |
| Exceptions |  <ul><li>2. If system fails to delete habit even from database<ul><li>2.1. System displays error</li><li>2.2. System terminates use case</li></ul></li></ul> |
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
| Preconditions | The type of habit and habit event exists.<br>The type of habit is viewed by the participant. (use case 4)|
| Postconditions | none |
| Basic Flow | <ul><li>1. System displays view habit event and its details</li><li>2. Participant can view the specific habit event and all of its details</li><li>3. Participant exits</li></ul> |
| Exceptions |  <ul><li>1. If system fails to bring up habits<ul><li>1.1. System displays error</li><li>1.2. System terminates the use case</li></ul></li><li>2. If system fails to bring up details of habit event from database<ul><li>2.1. System displays error</li><li>2.2. System terminates the use case</li></ul></li></ul> |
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
| Preconditions | The type of habit and habit event exists.<br>The habit event is viewed. (use case 8)|
| Postconditions | none |
| Basic Flow | <ul><li>1. Participant can edit the date, comment, picture, and event location for the habit event</li><li>2. Participant presses “save”</li></ul> |
| Exceptions |  <ul><li>1. If system fails to get current location if adding in that way<ul><li>1.1. System displays error</li><li>1.2. System terminates the use case</li></ul></li><li>2. If system is unable to save the changes made to the habit event to the database<ul><li>2.1. System displays error</li><li>2.2. System terminates the use case</li></ul></li></ul>|
| Qualities | |
| Constraints| <ul><li>Cannot have two habit events on the same day</li><li>Cannot change habit event day to be before habit start date</li><li>Comment can have no more than 20 characters</li><li>System administrator limits storage of image to be under 65536 bytes</li></ul> |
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
| Basic Flow | <ul><li>1. System prompts participant to enter information required to create a user profile</li><li>2. Participant enters name, username, email, and password</li><li>3. System validates if the name and username exists in the database</li><li>4. System validates if the email entered is valid</li><li>5. New user profile is added to the database and participant is automatically signed in</li></ul> |
| Exceptions |  <ul><li>3. If username and email already exists in database<ul><li>3.1. System displays error</li><li>3.2. System returns to step 1</li></ul></li><li>4. If email is invalid<ul><li>4.1. System displays error</li><li>4.2. System returns to step 1</li></ul></li><li>5. If system is unable to add new user profile to the database<ul><li>5.1. System displays error</li><li>5.2. System terminates the use case</li></ul></li></ul> |
| Qualities | |
| Constraints| <ul><li>Cannot have two users with the same username</li><li>Cannot have two users with the same email</li><li>Email has to be a real email address (person@example.com)</li><li>Password has to be at least 7 characters with 1 uppercase, 1 lowercase and a number.</li></ul> |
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
| Basic Flow | <ul><li>1. System prompts participant to enter username and password</li><li>2. Participant enters in their username and password</li><li>3. Participant selects “sign in”</li><li>4. System validates if username and password is valid</li><li>5. System displays main screen</li></ul> |
| Exceptions |  <ul><li>4. If username does not exist or password is incorrect<ul><li>4.1. System displays error</li><li>4.2. System returns to step 1</li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 12 - ViewHabitEventHistory
| Use Case Name | ViewHabitEventHistory |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Participant view their habit event history |
| Trigger | Participant selects “habit event history” |
| Preconditions | Habits exist to display |
| Postconditions | Habit event and associated images/data removed from database |
| Basic Flow | <ul><li>1. Habit events are displayed in reverse chronological order (recent are first)</li><li>2. Participant can choose to filter habit history to show a particular type of habit or based on habit events whose comment text contains a given word.</li><li>3. Participant exits this view</li></ul> |
| Exceptions |  <ul><li>1. If system cannot pull habit history from database<ul><li>1.1. System displays error</li><li>1.2. System terminates the use case</li></ul></li><li>2. If system fails to filter based on user input<ul><li>2.1. System displays error</li><li>2.2. System returns to step 1</li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 13 - AskToFollow
| Use Case Name | AskToFollow |
| ------------- | -------------- |
| Participating actors | Participant1, Participant2 |
| Goal | Participant2 can view another participant’s habits |
| Trigger | Participant1 selects “follow” of Participant2. |
| Preconditions | Multiple participants exist.<br>Participant1 is viewing list of other users. |
| Postconditions | Participant1 requests to follow Participant2 |
| Basic Flow | <ul><li>1. Follow request is sent to Participant2</li></ul> |
| Exceptions |  <ul><li>1. If system fails to send follow request to Participant2<ul>
<li>1.1. System displays error</li><li>1.2. System terminates the use case</li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes | <ul><li>pending requests are received when a user goes back online if they were in offline mode</li></ul> | 

***
## USE CASE 14 - RespondToFollowRequest
| Use Case Name | RespondToFollowRequest |
| ------------- | -------------- |
| Participating actors | Participant1, Participant2 |
| Goal | Participant1 can accept/reject Participant2’s follow request |
| Trigger | Participant1 selects “accept” or “reject” |
| Preconditions | Follow request was sent to Participant1<br>Participant1 is viewing follow requests list |
| Postconditions | Participant2’s request is either deleted or approved |
| Basic Flow | <ul><li>1. Participant1 selects Participant2’s request and chooses either “accept” or “reject”<ul><li>1.1. Upon rejection, system deletes the follow request from the list</li><li>1.2. Upon accepting, system allows Participant2 ability to view statuses of all of Participant1’s habits, as well as the most recent event.</li></ul></li><li>2. System updates follow request status and response is sent to Participant2</li></ul> |
| Exceptions |  <ul><li>1. If system fails to reject or accept follow request from Participant2<ul><li>1.1. System displays error message</li><li>1.2. System terminates use case</li></ul></li><li>2. If system fails to send status update to Participant2<ul><li>2.1. System displays error message</li><li>2.2. System terminates use case</li></ul></li></ul> |
| Qualities | |
| Constraints| <ul><li>Cannot send follow request if offline</li></ul> |
| Includes | | 
| Extends | | 
| Notes | <ul><li>This is a one way follow request, accepting does not mean Participant1 is following Participant2 as well</li></ul> | 

***
## USE CASE 15 - ViewFollowedUserHabits
| Use Case Name | ViewFollowedUserHabits |
| ------------- | -------------- |
| Participating actors | Participant1, Participants they follow |
| Goal | Participant1 views habit statuses of other Participants |
| Trigger | Participant1 selects “view other participants” |
| Preconditions | Participant1 is following other participants |
| Postconditions | none |
| Basic Flow | <ul><li>1. System displays Participant1’s list of habit statuses (statistics about their habit, along with their most recent habit event) of the participants they are granted to follow</li><li>2. Participant1 exits this view</li></ul> |
| Exceptions |  <ul><li>1. If system fails to retrieve list habit statuses from other participants<ul><li>1.1. System displays error</li><li>1.2. System terminates use case</li></ul></li></ul> |
| Qualities | |
| Constraints| <ul><li>Need to be online to view other participants and their activity</li><li>List is ordered by participant identifier then habit title</li></ul> |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## USE CASE 16 - ViewMap
| Use Case Name | ViewMap |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Participant selects “view map” |
| Trigger | Participant selects “Delete habit event” |
| Preconditions | At least one habit event has been assigned a location |
| Postconditions | none |
| Basic Flow | <ul><li>1. System loads map with dots for habit events from their filtered habit history list</li><li>2. Participant can select “other participants” to view  the most recent habit event from each habit from who they follow</li><li>3. Participant can select “highlight” to view habit events of their own and by other participants that are within 5km of the current location</li><li>4. Participant exits this map view</li></ul> |
| Exceptions |  <ul><li>1. If system fails to retrieve map of area<ul><li>1.1. System displays error</li><li>1.2. System terminates use case</li></ul></li><li>3. If system fails to retrieve current location<ul><li>3.1. System displays error</li><li>3.2. System returns to step 1</li></ul></li></ul> |
| Qualities | |
| Constraints| <ul><li>Need to be online to view locations of followed user’s activity</li><li>Would need a local map to view locations of personal activities if offline</li><ul> |
| Includes | | 
| Extends | | 
| Notes | <ul><li>As wow factor -- you can click on a map point and view the habit event details</li><ul> | 

***
## USE CASE 17 - ResetPassword
| Use Case Name | ResetPassword |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Participant can reset password if they forgot their password |
| Trigger | On start, participant selects “Forgot Password” |
| Preconditions | User profile exists in the database |
| Postconditions | none |
| Basic Flow | <ul><li>1. Participant enters in their username and the email linked to the username</li><li>2. System validates if the username is in the database and if the email matches the username</li><li>3. System sends an email to the Participant’s email regarding the reset password</li></ul> |
| Exceptions |  <ul><li>2. If the username is invalid or the email does not match the username<ul><li>2.1. System displays error message</li><li>2.2. System returns to step 1</li></ul></li><li>3. If the system fails to send an email to the Participant’s email<ul><li>3.1. System displays error message</li><li>3.2. System terminates the use case</li></ul></li></ul> |
| Qualities | |
| Constraints|  |
| Includes | | 
| Extends | | 
| Notes |  | 

***
## Use
