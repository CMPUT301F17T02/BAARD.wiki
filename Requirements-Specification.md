## USE CASE 1 - CreateNewHabit 

| Use Case Name | CreateNewHabit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Save new habit to the database |
| Trigger | Participant selects “create new habit” button |
| Preconditions | None |
| Postconditions | New habit is added to the database associated with the participant account |
| Basic Flow | <ol><li>Participant presses “create new habit” button</li><li>System prompts user to enter information such as title, reason, date to start, plan for what days of the week the habit should regularly occur. </li><li>Participant enters in corresponding information about the habit.</li><li>Participant presses save.</li><li>Habit is saved to database.</li></ol>|
| Exceptions | 4. If participant fails to meet the constraints for the information entered.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.1 System displays error message.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2. System returns to step 3.<br>5. If habit fails to save to database.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1 System displays error message.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2 System goes back to previous screen |
| Qualities | |
| Constraints| <ul><li>Date to start must be current date or future date</li><li>Title must be unique (user cannot have two “jump rope” habits)</li><li>Title must be no more than 20 characters</li><li>Habit reason must be no more than 30 characters</li><li>Participant must enter the title, habit reason and date to start</li><li>Participant must enter the days of the week that it should regularly occur</li></ul>|
| Includes | | 
| Extends | | 
| Notes | | 


***

## USE CASE 2 - DeleteHabit
| Use Case Name | Delete Habit |
| ------------- | -------------- |
| Participating actors | Participant |
| Goal | Delete habit from the database |
| Trigger | Participant selects “delete” button |
| Preconditions | The habit exists in the database |
| Postconditions | Habit is deleted from the database associated with the participant account |
| Basic Flow | <ol><li>Participant presses “delete” button</li><li>System prompts participant to make sure the habit wants to be erased. </li><li>Participant presses “yes” or “no" </li><li>Habit is removed from database or action is cancelled</li></ol>|
| Exceptions | 4. If habit fails to remove from database. <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.1. System displays error message and goes back to previous screen.  |
| Qualities | |
| Constraints| |
| Includes | | 
| Extends | | 
| Notes | | 


***