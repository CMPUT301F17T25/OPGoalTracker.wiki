### Habits
+ US 01.01.01 Add New Habit
+ US 01.03.01 Habit Detail
+ US 01.04.01 Edit Habit 
+ US 01.05.01 Delete Habit 
+ US 01.07.01 See TODO
+ US 01.08.01 View Habit Plan Status

### Habit Event
+ US 02.01.01 Add New Habit Event
+ US 02.04.01 Habit Event Detail
+ US 02.05.01 Edit Habit Event
+ US 02.06.01 Delete Habit Event
+ US 02.07.01 Limit on Image
+ US 02.08.01 Admin Edit Event

### Profile
+ US 03.01.01 Uniquely Identifiable
+ US 03.02.01 Edit Profile

### Habit, Following and Sharing
+ US 04.01.01 View Self Habit History
+ US 04.02.01 Filter Habit List
+ US 04.03.01 Filter By Keyword

### Habit Following and Sharing
+ US 05.01.01 Ask to Follow
+ US 05.02.01 Accept Follower
+ US 05.03.01 Following Habit List

### Geolocation and Maps
+ US 06.01.01 Attach Event Location
+ US 06.02.01 Own Habit Events Mapped
+ US 06.03.01 Following Events Mapped
+ US 06.04.01 Highlight Event Around

### Offline Behavior
+ US 07.01.01 Change Habit Offline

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
||3.	Participant selects first message input box and enters the title of habit|
||4.	Participant selects second message input box and enters reason|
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
||3. If participant types nothing in title input box |
||3.1 System displays an error|
||3.2 Return to step 3 with existing message|
| | |
||4. If participant types more than 30 characters then save|
||4.1 System displays an error|
||4.2 Return to step 4 with existing message|
|  |
||4. If participant types nothing in reason input box |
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
| Exceptions | 3. If participant types nothing in message input box |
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
| Exceptions | 3. If participant types nothing in message input box for detail of event|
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


| Use ID | US 02.08.01 |
| --- | --- |
| Use Case Name | Admin Edit Event |
| Primary Actors | System Admin |
| Goal | Edits a participant&#39;s Habit event |
| Trigger | System Admin decides to edit a participant&#39;s habit event |
| Precondition | None |
| Postcondition | The participant&#39;s habit event is edited |
| Basic flow |
||1. The system admin find something wrong with an event and clicks on edit
||2. The system admin makes the changes to the event in a similar fashion to how the participant would be able to edit it
||3. The systems admin clicks the update button
||4. System modifies the event and sends it to the server
||5. The systems admin is shown the edited habit event
| Exceptions | 4.Internet Connection offline 
||4. Elastic search server Error
| Related Use | US 02.05.01 Edit Habit Event |


| Use ID | US 03.01.01 |
| --- | --- |
| Use Case Name | Uniquely Identifiable |
| Primary Actors | Habit Tracker |
| Goal | Be uniquely identifiable |
| Trigger | Participant clicks check availability on the register page |
| Precondition | Participant is on the register page |
| Postcondition | Participant is notified that the username is uniquely available |
| Basic flow |1. Participant enters the username desired
||2. Participant presses check availability
||3. System checks if username exists already or if it is available
||4. System outputs a message if the username is available
| Exceptions | 3. Username already exist in the system, username are unique and cannot have duplicates
||3.1 System displays error message "username already taken"|
||3.2 Back to step 1 |
||3. Offline Error |
| Related Use Case | US 08.01.01 Register |

| Use Case Name | US 03.02.01 |
| --- | --- |
| Use Case Name | Edit Profile |
| Primary Actors | Participant |
| Goal | Edits a participant&#39;s profile |
| Trigger | System Admin decides to edit a participant&#39;s habit event |
| Precondition | None |
| Postcondition | The participant&#39;s habit event is edited |
| Basic flow |
||1. The system admin find something wrong with an event and clicks on edit
||2. The system admin makes the changes to the event in a similar fashion to how the participant would be able to edit it
||3. The systems admin clicks the update button
||4. System modifies the event and sends it to the server
||5. The systems admin is shown the edited habit event
| Exceptions | 4.Internet Connection offline 
||4. Elastic search server Error
| Related Use | US 02.05.01 Edit Habit Event |

| Use Case ID | US 04.01.01 |
| --- | --- |
| Use Case Name | View Self Habit History |
| Primary Actors | Participant |
| Goal | View the Participant&#39;s habits as a list, sorted in reverse chronological order |
| Trigger | Participant clicks on the MyHabitHistory button |
| Precondition | Participant is logged in |
| Postcondition | On success, Participant&#39;s habits are shown in a list sorted in reverse chronological order |
| Basic flow |1. User presses the participant tab|
||2. System gets a list of all user's habit activities
||3. System presents the user's habit activities
| Exceptions | 2. Offline
||2.1 System alerts user that the device is offline with the message &quot;Cannot update information&quot;2.2 Presents a previously loaded version of habits instead |
| Related Use Case | US 08.02.01 Log in |



| Use Case ID | US 04.02.01 |
| --- | --- |
| Use Case Name | Filter Habit List |
| Primary Actors | Participant |
| Goal | Participant filters the habit history to show only a particular type of habit |
| Trigger | Participant clicks on filter button on the MyHabitHistory screen |
| Precondition | Participant is in habit history page |
| Postcondition | On success, only habit events of the selected type are displayed |
| Basic flow |
||1. User selects which habit type they want to filter
||2. System gets a list of habit events of that habit type
||3. System presents the list of filtered habit events
| Exceptions | 2. Offline error
||2.1 Prints out an error message
||2.2 System searches previously loaded version of habits instead2.3 System presents a list of filtered habit events based on the previously loaded data |
| Related Use Case | US 04.01.01 View Self Habit History |

| Use Case ID | US 04.03.01 |
| --- | --- |
| Use Case Name | Filter By Keyword |
| Primary Actors | Participant |
| Goal | Participant filters the habit history to show habit activity with a specific word |
| Trigger | Clicking the search button |
| Precondition | Participant is in the habit history page |
| Postcondition | On success, only habit events containing the keyword are displayed |
| Basic flow |1. Participant inputs the keyword(s)
||2. System gets a list of habit events containing the keywords
||3. System presents the list of filtered habit events
| Exceptions | 2. Offline Error2.1 Prints out an error message
||2.2 System searches previously loaded version of habits instead
||2.3 System presents a list of filtered habit events based on the previously loaded data |
| Related Use Case | US 04.01.01 View Self Habit History |



| Use Case ID | US 05.01.01 |
| --- | --- |
| Use Case Name | Ask To Follow |
| Primary Actors | Participant |
| Goal | Participant can ask another participant for permission to follow the second participant |
| Trigger | Participant clicks the follow button on another participant&#39;s profile |
| Precondition | Participant must be on another participant&#39;s page |
| Postcondition | On success, participant will have asked the other participant to follow them |
| Basic flow |
||1. User presses the follow button on another participant's profile
||2. System notifies the other participant of current participant&#39;s request
||3. System notifies the participant that a notification has been sent to the other participant
| Exceptions | 2.Internet Connect Error2. ElasticSearch Server Error |
| Related Use Case | US 05.02.01 Accept Follower |

| Use Case ID | US 05.02.01 |
| --- | --- |
| Use Case Name | Accept Follower |
| Primary Actors | Participant |
| Goal | Participant accepts a follow request from another participant |
| Trigger | Participant click on accept on a follow request page |
| Precondition | Participant receives a follow request |
| Postcondition | On success,  the participant that sent the follow request now is granted permission to view participant&#39;s habits and most recent events |
| Basic flow |1. Participant clicks accepts
||2. System adds participant to sender&#39;s following list
||3. System notifies Participant that the follow request has been successfully accepted
| Exceptions | 2. Internet Connection Error2. ElasticSearch Server Error |
| Related Use Case | -US 05.01.01 Ask To Follow |



| Use Case ID | US 05.03.01 |
| --- | --- |
| Use Case Name | Following Habit List |
| Primary Actors | Participants |
| Goal | Allow participant to view the habit and most recent event for each habit type |
| Trigger | Participant clicks on following status screen |
| Precondition | None |
| Postcondition | On success, the participant is displayed a list composing of the habit and most recent even of the participant&#39;s followers |
| Basic flow |
||1. Participant clicks on the button to display following habits
||2. System collects the habit types and events from all of the participant being followed by the participant
||3. Participant is displayed a list of habit and events
| Exceptions | 2. Internet Connection Error
||2. ElasticSearch Server Error |
| Related Use Case |   |



| Use ID | US 06.01.01 |
| --- | --- |
| Use Case Name | Attach event location |
| Primary Actors | Participant |
| Goal | Add a location to a habit event |
| Trigger | Participant clicks add location while creating the event |
| Precondition | An habit event is being created or edited |
| Postcondition | A location has been added to the habit event |
| Basic flow |1. Participant clicks on the button to add a location
||2. System stores his current location
||3. Participant return to event creation screen and the map location has been added
| Exceptions | 2. GPS location not found |
| Related Use Cases | US 02.01.01 Add New Habit Event|
||US 02.05.01 Edit Habit Event |



| Use ID | US 06.02.01 |
| --- | --- |
| Use Case Name | Own Habit Events Mapped |
| Primary Actors | Participant |
| Goal | To see the participant&#39;s habit events on a map |
| Trigger | Clicking the map button on the list view screen |
| Precondition | The participant is in his own habit event list screen |
| Postcondition | On success, the participant is shown a map on which all habit events that has location added are displayed on the map |
| Basic flow |1. Participant clicks on the display on map button
||2. System shows the participant a map with the events that contains a map location.
| Exceptions | 2.GPS signal not found |
| Related use Cases | US 04.01.01 View Self Habit History|
||US 06.01.01 Attach event location  |



| Use Case ID | US 06.03.01 |
| --- | --- |
| Use Case Name | Following Events Mapped |
| Primary Actors | Participant |
| Goal | Have the habit events of the users the participant is following on a map |
| Trigger | Clicking the map button on the following list screen |
| Precondition | The participant is in his following habit list screen |
| Postcondition | The participant is shown a map with the habit events |
| Basic flow |1. Participant clicks on the display on map button
||2. System shows the participant a map with all following events that have a map location
| Exceptions | 2.GPS not found |
| Related use Cases | US 05.03.01 Following Habits List|
||US 06.01.01 Attach event location |



| Use Case ID | US 06.04.01 |
| --- | --- |
| Use Cane Name | Highlight Event Around |
| Primary Actors | Participant |
| Goal | Have the events within a 5km radius of where the participant&#39;s current location highlighted |
| Trigger | Participant presses the around me button |
| Precondition | Participant is on the map screen with events on the map |
| Postcondition | Events close to the participant are highlighted |
| Basic flow |1. User presses the highlight around me button|
||2. System gets all the events on the map and checks for events that are close enough to the user&#39;s current location|
||3. System shows a new map where the events close are highlighter|
| Exceptions | 2.GPS not found |
| Related Use Cases | US 06.01.01 Attach event location|
||US 06.02.01 Own Habit Event Mapped|
||US 06.03.01 Following Event Mapped |



| Use Case ID | US 07.01.01 |
| --- | --- |
| Use Case Name | Change Habit Offline |
| Primary Actors | Participant |
| Goal | Have changes made to habits while offline synchronized once the participant gets connectivity |
| Trigger | Participant adds, edits or removes an habit event while offline |
| Precondition | Participant is offline |
| Postcondition | Participant&#39;s changes will synchronize with the server once connectivity is available |
| Basic flow |1. Participant makes a change to habits while offline
||2. Systems saves the changes made
||3. System awaits connectivity
||4. System synchronizes with the server when possible
| Exceptions | 2. ElasticSearch Server Error |
| Related Case Use | US 01.01.01 Add New Habit|
||US 01.04.01 Edit Habit|
||US 01.05.01 Delete Habit|
||US 02.01.01 Add New Habit Event|
||US 02.05.01 Edit Habit Event|
||US 02.06.01 Delete Habit Event|
||US 06.01.01 Attach event location |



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
||4. Participant clicks finish
||5. System Administrator verify if the account is valid or not
||6. On success, account is created
| Related Use Cases | US 03.01.01 (unique participant);US 07.01.01 (offline);US 08.02.01 (Log in) 
| Exceptions | 3. Email already exists, cannot generate duplicates
||3.1 System displays an error
||3.2 back to step 3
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
| Basic Flow |1. Participant inputs his userid
||2. Participant clicks log in
||3. System Administrator verifies these information
||4. On success, log in
| Related Use Cases | US 03.01.01 (unique participant);US 07.01.01 (offline) |
| Exceptions | 1. Account does not exists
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