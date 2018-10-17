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
| **Use Case Name** | ViewProblemList |
| **Participating Actors** | Patient |
| **Goal** | Patient can browse list of problems with titles, dates, and number of records. |
| **Trigger** | Patient selects View Problem List option. |
| **Precondition** | Patient |
| **Postcondition** |  |
| **Basic Flow** |1. System displays the list of problems, each with an edit, delete, and add record option. Each problem displays the corresponding title, date, and number of records.|
| **Exceptions** |1. System fails to load list <br> 1.1 System displays error message <br> 1.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, system should load the locally stored list. <br> List needs to contain options to edit, delete problems.|
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 01.02.01](User-Stories#us-010201) <br> [US 01.03.01](User-stories#us-010301) <br> [US 01.04.01](User-stories#us-010401) <br> [US 01.05.01](User-stories#us-010501) <br> [US 08.01.01](User-stories#us-080101)|
| **Notes** | |
| **Open Issues** | |


***

| **UCID** | TB-UC-21 |
| --- | --- |
| **Use Case Name** | EDIT THIS INCLUDING THIS FEILD|
| **Participating Actors** | Patient |
| **Goal** | Edit details for an existing problem. |
| **Trigger** | Patient selects Edit Problem option. |
| **Precondition** | Patient is viewing Problems List and knows the problem they wish to edit. |
| **Postcondition** | On success, patient is informed that the changes have been saved. |
| **Basic Flow** | 1. System prompts user to enter new information. <br> 2. Patient enters the new information and presses the Save option. <br> 3. System saves the new problem information. <br> 4. System informs patient that changes have been saved.|
| **Exceptions** | 3. Information to be saved is invalid. <br> 3.1 System displays an error. <br> 3.2 System returns to step 1. |
| **Qualities** |  |
| **Constraints** | If user is offline, the problem should be synced to server once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** |  |
| **Extends** | TB-UC-2 | 
| **Related Artifacts** | [US 01.03.01](User-Stories#us-010301) <br> [US 01.01.02](User-stories#us-010102) <br> [US 01.01.03](https://github.com/CMPUT301F18T19/HADA/wiki/User-Stories#us-010103) <br> [US 08.01.01](User-Stories#us-080101)|
| **Notes** |  |
| **Open Issues** |  |