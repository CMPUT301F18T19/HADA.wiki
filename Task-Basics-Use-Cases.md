Can you see this?

| **UCID** | TB-UC-1 |
| --- | --- |
| **Use Case Name** | PatientAddProblem |
| **Participating Actors** | Patient |
| **Goal** | Patient adds a new problem |
| **Trigger** | Patient chooses the Add Problem option |
| **Precondition** | Patient knows of the problem, the date started, and can provide a description. |
| **Postcondition** | On success, patient is informed that problem has been saved. |
| **Basic Flow** | 1. System prompts patient to add title, date started, and brief description. <br> 2. Patient enters required information and patient chooses Save option. <br> 3. System verifies that data is correctly formatted and saves the problem. <br> 4. System informs user that the problem was recorded.|
| **Exceptions** | 3. If title length exceeds set maximum length, or description exceeds maximum length, or title is blank <br> 3.1 System displays an error <br> 3.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, the problem should be synced to server once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 01.01.01](User-Stories#us-010101) <br> [US 01.01.02](User-Stories#us-010102) <br> [US 01.01.03](User-Stories#us-010103) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |


***



| **UCID** | TB-UC-2 |
| --- | --- |
| **Use Case Name** | ViewProblemList |
| **Participating Actors** | User (Patient or Care Provider) |
| **Goal** | User can browse list of problems with titles, dates, and number of records. |
| **Trigger** | User selects View Problem List option. |
| **Precondition** | If user is a patient, they have selected the View Problem List option. If user is a care provider, they have already selected a specific patient from the View Patient List option for which they wish to browse problems.|
| **Postcondition** | System returns a list of all problems associated with the patient. |
| **Basic Flow** |1. System displays the list of problems. If the user is a patient, each has an edit, delete, and add record option. Each problem displays the corresponding title, date, and number of records.|
| **Exceptions** |1. System fails to load list <br> 1.1 System displays error message <br> 1.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, system should load the locally stored list. <br> List needs to contain options to edit, delete problems if user is a patient.|
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 01.02.01](User-Stories#us-010201) <br> [US 01.03.01](User-stories#us-010301) <br> [US 01.04.01](User-stories#us-010401) <br> [US 01.05.01](User-stories#us-010501) <br> [US 08.01.01](User-stories#us-080101)|
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |


***

| **UCID** | TB-UC-2-1 |
| --- | --- |
| **Use Case Name** | PatientEditProblem |
| **Participating Actors** | Patient |
| **Goal** | Edit details for an existing problem. |
| **Trigger** | Patient selects Edit Problem option. |
| **Precondition** | Patient is viewing Problems List and knows the problem they wish to edit. |
| **Postcondition** | On success, patient is informed that the changes have been saved. |
| **Basic Flow** | 1. System prompts user to enter new information. <br> 2. Patient enters the new information and presses the Save option. <br> 3. System verifies information is correct, saves the new problem information. <br> 4. System informs patient that changes have been saved.|
| **Exceptions** | 3. Information to be saved is invalid. <br> 3.1 System displays an error. <br> 3.2 System returns to step 1. |
| **Qualities** |  |
| **Constraints** | If user is offline, the problem should be synced to server once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** |  |
| **Extends** | TB-UC-2 | 
| **Related Artifacts** | [US 01.03.01](User-Stories#us-010301) <br> [US 01.01.02](User-stories#us-010102) <br> [US 01.01.03](https://github.com/CMPUT301F18T19/HADA/wiki/User-Stories#us-010103) <br> [US 08.01.01](User-Stories#us-080101)|
| **Notes** |  |
| **Open Issues** |  |
| **Written By** | Anders | 


***

| **UCID** | TB-UC-2-2 |
| --- | --- |
| **Use Case Name** | PatientDeleteProblem |
| **Participating Actors** | Patient |
| **Goal** | Delete a selected problem from problems list. |
| **Trigger** | Patient selects the Delete Problem option. |
| **Precondition** | Patient is viewing the Problems List and knows what problem to delete.  |
| **Postcondition** | On success, patient is informed that the problem has been deleted. |
| **Basic Flow** | 1. System prompts patient to confirm they wish to delete the problem. <br> 2. Patient selects the confirm option. <br> 3. System deletes the problem and informs patient that the problem has been deleted.|
| **Exceptions** | 2. Patient selects the cancel option <br> 2.1 System returns to Problems List.   |
| **Qualities** |  |
| **Constraints** | If user is offline, the problem should be deleted from server once network connection has returned. |
| **Includes** |  |
| **Extends** | TB-UC-2 | 
| **Related Artifacts** | [US 01.04.01](User-Stories#us-010401) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** |  |
| **Open Issues** |  |
| **Written By** | Anders |

***

| **UCID** | TB-UC-2-3 |
| --- | --- |
| **Use Case Name** | ViewProblem |
| **Participating Actors** | User (patient or care provider) |
| **Goal** | Displays a list of associated records for a given problem, with each record displaying its title, description, photo, and timestamp. |
| **Trigger** | User selects a problem from the Problems List. |
| **Precondition** | User is logged in. User is viewing the Problems List and knows what Problem they want to view.  |
| **Postcondition** | System returns a list of all records associated with the problem. |
| **Basic Flow** | 1. System loads the list of all records associated with the problem selected. Each displays a title, description, photo, and timestamp. |
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** | If user is offline, the list should load from what was saved locally. |
| **Includes** |  |
| **Extends** | TB-UC-2 | 
| **Related Artifacts** | [US 02.01.01](User-Stories#us-010401) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** |  |
| **Open Issues** |  |
| **Written By** | Anders |

| **UCID** | TB-UC-3 |
| --- | --- |
| **Use Case Name** | ProblemSlideshow |
| **Participating Actors** | Patient |
| **Goal** | Patient browses through sample photos from their records, animating the changes of their medical issue |
| **Trigger** | Patient chooses the slideshow option while viewing a problem |
| **Precondition** | Patient knows of the problem, and has provided multiple photos and records. |
| **Postcondition** | Slideshow starts and patient can tap to swap to next photo |
| **Basic Flow** | 1. Patient selects a problem from the problem list. <br>2. Patient selects "View slideshow" button. <br>3.System retreives sample photos from all past records <br>4.System displays the images on screen <br>5.User taps on screen to cycle through each photo chronoligically|
| **Exceptions** | 1. Problem details fail to load. <br> 1.1 System displays an error <br> 1.2 System returns to step 1. <br> 3. System fails to find photos. <br> 5.1 System displays an error <br> 5.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If the user is offline, the local save will be loaded and used to display the slideshow  |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |[US 02.09.01](User-Stories#us-020901)<br> [US 02.10.01](User-Stories#us-021001) <br> [US 08.01.01](User-Stories#us-080101)|
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe |