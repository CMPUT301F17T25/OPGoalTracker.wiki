### Habits
+ US 01.01.01 Add New Habit
+ US 01.03.01 Habit Detail
+ US 01.04.01 Edit Habit 
+ US 01.05.01 Delete Habit 
+ US 01.07.01 See TODO
+ US 01.08.01 View Habit Plan Status

### Habit Event
+ US 02.02.01 Add New Habit Event
+ US 02.04.01 Habit Event Detail
+ US 02.05.01 Edit Habit Event
+ US 02.06.01 Delete Habit Event
+ US 02.07.01 Limit on Image

### Register, Log in and out
+ US 08.01.01 Register 
+ US 08.02.01 Log in 
+ US 08.03.01 Log out


|Use Case ID  |	US 01.01.01|
| ------------- | ------------- |
|Use Case Name	|Add New Habit|
|Participating Actors|	Participant|
|Goal|	Allow participant to add a new type of habit|
|Trigger	|Click the “ADD HABIT” button|
|Preconditions	|Participant has already logged in|
|Post-condition	|New habit is created and it shows on the habit list|
|Basic Flow	|1.	Participant press “ADD HABIT” button|
||2.	Participant goes into add habit page|
||3.	Participant selects first textView and enters the title of habit|
||4.	Participant selects second textView and enters reason|
||5.	Participant selects third datePicker and chooses date to start|
||6.	Participant selects fourth DayOfWeek and plans what days of the week the habit should regularly occur|
||7.	Participant clicks the “SAVE” button|
||8.	Participant sends a request to server to record this event|
||9.	Participant returns to home page with this new habit type created|
|Related Use Cases	|US 01.02.01 (Add Habit Plan); |
||US 01.06.01 (Limit on Title and Reason);|
||US 07.01.01 (offline)|
|Exceptions	|3. If participant types more than 20 characters then save|
||3.1 System displays an error|
||3.2 Return to step 3 with existing message|
| | |
||3. If participant types nothing in title textView|
||3.1 System displays an error|
||3.2 Return to step 3 with existing message|
| | |
||4. If participant types more than 30 characters then save|
||4.1 System displays an error|
||4.2 Return to step 4 with existing message|
|  |
||4. If participant types nothing in reason textView|
||4.1 System adds “no reason” as text|
||4.2 Continue to step 5|
|    |
||5. If participant enters a future date or does not enter any date|
||5.1 System uses current date as default|
||5.2 Continue to step 6|
|  |  |
||8. Offline error|
||8.1 Save the existing habit and wait to send request when online.|

| Use Case ID | US 01.03.01 |
| --- | --- |
| Use Case Name | Habit Detail |
| Participating Actors | Participant |
| Goal | Allow participant to look at the details of an existing habit |
| Trigger | Select a habit in the list |
| Preconditions | Participant has already logged in and at least one habit exists |
| Post-condition | The habit&#39;s detail is shown on screen |
| Basic Flow |1. Participant selects a habit in the list|
||2. The habit&#39;s detail is shown on screen|
| Related Use Cases | US 01.04.01 (Edit Habit); |
| Exceptions | No exceptions. |

| Use Case ID | US 01.04.01 |
| --- | --- |
| Use Case Name | Edit Habit |
| Participating Actors | Participant |
| Goal | Allow participant to edit an existing habit |
| Trigger | Long press to select a habit in the list then click the &quot;EDIT HABIT&quot; button |
| Preconditions | Participant has already logged in and at least one habit exists |
| Post-condition | Habit is modified and return to detail page |
| Basic Flow |1. Participant long presses to select a habit in the list then click the &quot;EDIT HABIT&quot; button
|| 2. Participant goes into edit habit page|
|| 3. Participant selects information they want to change and modify the change|
|| 4. Participant clicks the &quot;UPDATE&quot; button|
|| 5. Participant sends a request to server to record this event|
|| 6. Participant returns to detail page with the updated habit|
| Related Use Cases | US 01.02.01 (Add Habit Plan);US 01.03.01 (Habit Detail);US 01.06.01 (Limit on Title and Reason);US 07.01.01 (offline) |
| Exceptions | 3. If participant types more than 20 characters for title or more than 30 characters for reason or nothing for title then save|
|| 3.1 System displays an error|
|| 3.2 Return to step 3 with existing message|
| |  |
|| 5. Offline error|
|| 5.1 Save the existing habit and wait to update when online. |

| Use Case ID | US 01.05.01 |
| --- | --- |
| Use Case Name | Delete Habit |
| Participating Actors | Participant |
| Goal | Allow participant to delete an existing habit |
| Trigger | Long press to select a habit in the list then click the &quot;DELETE&quot; button |
| Preconditions | Participant has already logged in and at least one habit exists |
| Post-condition | Habit is deleted and update the habit list |
| Basic Flow |1. Participant long presses to select a habit in the list then clicks the &quot;DELETE&quot; button|
||2. Participant is prompted if they are sure they want to delete|
||3. Participant clicks &quot;YES&quot; button|
||4. Participant sends a request to server to record this event|
||5. Habit is deleted and update the list|
| Related Use Cases | US 07.01.01 (offline) |
| Exceptions | 4. Offline error
||4.1 Can only delete when online. |


| Use Case ID | US 01.07.01 |
| --- | --- |
| Use Case Name | See TODO |
| Participating Actors | Participant |
| Goal | Allow participant to look at what habits to do today |
| Trigger | Select TODO button |
| Preconditions | Participant has already logged in |
| Post-condition | What should be done today is shown on screen |
| Basic Flow |1. Participant selects TODO button|
||2. Participant goes into TODO page|
||3. What should be done today is shown on screen|
| Related Use Cases |   |
| Exceptions |  |

| Use Case ID | US 01.08.01 |
| --- | --- |
| Use Case Name | View Habit Plan Status |
| Participating Actors | Participant |
| Goal | Allow participant view how closely he/she is following plan |
| Trigger | Click the &quot;VIEW PLAN STATUS&quot; button |
| Preconditions | Participant has already logged in |
| Post-condition | A bar chart for each habit type will be shown |
| Basic Flow |1. Participant clicks the &quot;VIEW PLAN STATUS&quot; button|
||2. Participant goes into view plan status page|
||3. A bar chart for each habit type will be shown|
| Related Use Cases |   |
| Exceptions | |

| Use Case ID | US 02.01.01 |
| --- | --- |
| Use Case Name | Add New Habit Event |
| Participating Actors | Participant |
| Goal | Allow participant to add a new habit event in event history list |
| Trigger | Click the &quot;ADD NEW EVENT&quot; button |
| Preconditions | Participant has already logged in and choose event bar |
| Post-condition | New habit event is created and it shows on the event history list |
| Basic Flow |1. Participant press &quot;ADD NEW EVENT&quot; button|
||2. Participant goes into add new event page|
||3. Participant need to enter all details about event|
||4. Participant can select to add photograph|
||5. Participant can select to add comment|
||6. Participant can select to add current location|
||7. Participant clicks the &quot;SAVE&quot; button|
||8. Participant sends a request to server to record this event|
||9. Participant returns to event history list page with this new event created|
| Related Use Cases | US 02.02.01(Optional Comment);US 02.03.01(Optional Photograph);US 02.07.01 (Limit on Image);US 06.01.01 (Current Location);US 07.01.01 (offline) |
| Exceptions | 3. If participant types nothing in textView|
||3.1 System displays an error|
||3.2 Return to step 3 with existing message|
||
||4. If participant choose an picture larger than 65535 bytes|
||4.1 System displays an error|
||4.2 Return to step 4 without the large image|
||
||5. If participant types more than 20 characters then save|
||5.1 System displays an error|
||5.2 Return to step 5 with existing message|
||
||8. Offline error|
||8.1 Save the existing event and wait to send request when online. |

| Use Case ID | US 02.04.01 |
| --- | --- |
| Use Case Name | Habit Event Detail |
| Participating Actors | Participant |
| Goal | Allow participant to look at the details of an existing event |
| Trigger | Select an event in the event history list |
| Preconditions | Participant has already logged in and at least one event exists |
| Post-condition | The event&#39;s detail is shown on screen |
| Basic Flow |1. Participant selects an event in the list|
||2. The event&#39;s detail is shown on screen|
| Related Use Cases | US 02.05.01 (Edit Habit Event); |
| Exceptions |  |

| Use Case ID | US 02.05.01 |
| --- | --- |
| Use Case Name | Edit Habit Event |
| Participating Actors | Participant |
| Goal | Allow participant to edit an existing habit |
| Trigger | Long press to select an event in the list then click the &quot;EDIT HABIT EVENT&quot; button |
| Preconditions | Participant has already logged in and at least one event exists |
| Post-condition | Event is modified and return to detail page |
| Basic Flow |1. Participant long presses to select an event in the list then click the &quot;EDIT HABIT EVENT&quot; button|
||2. Participant goes into edit habit event page|
||3. Participant selects information they want to change and modify the change|
||4. Participant clicks the &quot;UPDATE&quot; button|
||5. Participant sends a request to server to record this event|
||6. Participant returns to detail page with the updated habit event|
| Related Use Cases | US 02.02.01 (Optional Comment);US 02.03.01 (Optional Photograph);US 02.04.01 (Habit Event Detail);US 02.07.01 (Limit on Image);US 06.01.01 (Current Location);US 07.01.01 (offline); |
| Exceptions | 3. If participant types nothing in textView for detail of event|
||3.1 System displays an error
||3.2 Return to step 3 with existing message
||3. If participant choose an picture larger than 65535 bytes
||3.1 System displays an error
||3.2 Return to step 3 without the large image
||3. If participant types more than 20 characters for optional comment
||3.1 System displays an error
||3.2 Return to step 3 with existing message
||
||6. Offline error
||6.1 Save the existing event and wait to send request when online. |

| Use Case ID | US 02.06.01 |
| --- | --- |
| Use Case Name | Delete Habit Event |
| Participating Actors | Participant |
| Goal | Allow participant to delete an existing habit event |
| Trigger | Long press to select a habit event in the event history list then click the &quot;DELETE&quot; button |
| Preconditions | Participant has already logged in and at least one event exists |
| Post-condition | Event is deleted and update the event history list |
| Basic Flow |1. Participant long to select a habit event in the event history list then click the &quot;DELETE&quot; button
||2. Participant is prompted if they are sure they want to delete
||3. Participant clicks &quot;YES&quot; button
||4. Participant sends a request to server to record this event
||5. Event is deleted and update the event history list
| Related Use Cases | US 07.01.01 (offline) |
| Exceptions | 4. Offline error
||4.1 Can only delete when online. |

| Use Case ID | US 02.07.01 |
| --- | --- |
| Use Case Name | Limit on Image |
| Primary Actors | System Administrator |
| Secondary Actors | Participant |
| Goal | Not allow participant to save an image that is too large |
| Trigger | Participant selects an image and uploads it |
| Preconditions | Participant is in &quot;adding/editing habit event list page&quot; |
| Post-condition | Large images fail to upload |
| Basic Flow |1. Participant select an image on file
||2. System checks the size of the image
||3. System displays an error
||4. Large images fail to upload
| Related Use Cases | US 02.01.01 (Add Habit Event);US 02.03.01 (Optional Photograph);US 02.05.01 (Edit Habit Event); |
| Exceptions |   |

| Use Case ID | US 08.01.01 |
| --- | --- |
| Use Case Name | Register |
| Participating Actors | Participant |
| Secondary Actors | System Administrator |
| Goal | Allow participant to create an account that is used to log in |
| Trigger | Participant clicks on the register button |
| Preconditions | Participant is in &quot;log in page&quot; |
| Post-condition | Account created |
| Basic Flow |1. Participant selects register button|
||2. Participant goes into register page
||3. Participant enters a unique account name
||4. Participant enters a password
||5. Participant clicks finish
||6. System Administrator verify if the account is valid or not
||7. On success, account is created
| Related Use Cases | US 03.01.01 (unique participant);US 07.01.01 (offline);US 08.02.01 (Log in) |
| Exceptions | 3. Email already exists, cannot generate duplicates
||3.1 System displays an error
||3.2 back to step 3
||
||5. Offline
||5.1 Cannot register when offline |

| Use Case ID | US 08.02.01 |
| --- | --- |
| Use Case Name | Log in |
| Participating Actors | Participant |
| Secondary Actors | System Administrator |
| Goal | Allow participant to log in |
| Trigger | Participant clicks on the log in button |
| Preconditions | Participant is in &quot;log in page&quot; |
| Post-condition | Enter the app and go to the home page |
| Basic Flow |1. Participant inputs his email and password
||2. Participant clicks log in
||3. System Administrator verifies these information
||4. On success, log in
| Related Use Cases | US 03.01.01 (unique participant);US 07.01.01 (offline) |
| Exceptions | 1. Account and password does not match
||1.1 System displays an error
||1.2 Back to step 1 with existing username
||
||3. Offline
||3.1 Cannot log in when offline |

| Use Case ID | US 08.02.01 |
| --- | --- |
| Use Case Name | Log out |
| Participating Actors | Participant |
| Goal | Allow participant to log out |
| Trigger | Participant clicks on the log out button |
| Preconditions | Participant is already log in |
| Post-condition | Participant logs out |
| Basic Flow |1. Participant clicks log out button
||2. Participant is prompted if they are sure they want to log out
||3. Participant clicks &quot;YES&quot; button
||4. On success, log out
| Related Use Cases |  |
| Exceptions |   |