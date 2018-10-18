| **UCID** | UP-UC-1 |
| --- | --- |
| **Use Case Name** | CreateUserProfile|
| **Participating Actors** | Patient |
| **Goal** | Patient creates a new profile |
| **Trigger** | Patient opens the app for the first time, or was signed out. |
| **Precondition** | Patient installs the app and runs it for the first time. |
| **Postcondition** | On success, patient is signed in using their userid that they just created. All of their credetials are saved and backed up to a cloud server. |
| **Basic Flow** | 1. System prompts patient to create a UserID, enter their email, and phone number. <br> 2. Patient enters required information. <br> 3. Patient chooses "Create profile" option. <br> 4. System saves the profile. <br> 5. System logs in and displays the problems list.|
| **Exceptions** | 3. If UserID is not minimum length, or email is invalid, or phone number is invalid <br> 3.1 System displays an error <br> 3.2 System returns to step 1. <br> 4. System fails to save problem. <br> 4.1 System displays an error <br> 4.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, the profile should be synced to server once network connection has returned. <br> UserID should be at least 8 characters long. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 03.01.01](User-Stories#us-030101) <br> [US 03.01.02](User-Stories#us-030102) <br> [US 03.01.03](User-Stories#us-030103) |
| **Notes** | |
| **Open Issues** | |


***



| **UCID** | UP-UC-2 |
| --- | --- |
| **Use Case Name** | EditUserProfile |
| **Participating Actors** | Patient |
| **Goal** | Patient can edit the contact info related to their UserID |
| **Trigger** | Patient selects edit contact info option. |
| **Precondition** | Patient has created a profile|
| **Postcondition** |  |
| **Basic Flow** |1. System displays various contact pieces of contact info, each editable. <br>2. User can click and edit each peice of info to their liking. <br>3. User selects the save button <br>4. System verifies info is valid <br>5. System displayes a message saying that the user info was updated. |
| **Exceptions** |1. System fails to retrieve old info <br> 1.1 System displays error message <br> 1.2 System returns to step 1. <br> 4. System detects invalid input <br> 4.1 System displays error message <br> 4.2 System returns to step 1.  |
| **Qualities** | |
| **Constraints** | If user is offline, system should load the locally stored list. <br> User info that has been entered must be valid.|
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 03.02.01](User-Stories#us-030201)|
| **Notes** | |
| **Open Issues** | |