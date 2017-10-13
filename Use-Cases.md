### Habits
+ US 01.01.01 Add New Habit
+ US 01.03.01 Habit Detail
+ US 01.04.01 Edit Habit 
+ US 01.05.01 Delete Habit 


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