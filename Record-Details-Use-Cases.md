| **UCID** | RD-UC-1 |
| --- | --- |
| **Use Case Name** | AddNewRecord |
| **Participating Actors** | Patient |
| **Goal** | Patient adds a new record |
| **Trigger** | Patient chooses the Add record option while viewing a problem |
| **Precondition** | Patient knows of the problem, a title for the record, and can provide a photo and comment. |
| **Postcondition** | On success, patient is informed that record has been saved, and the list of records is updated. |
| **Basic Flow** | 1. System prompts patient to add title, date started, and brief description. <br> 2. Patient enters required information. <br> 3. Patient chooses Save option. <br> 4. System saves the problem. <br> 5. System informs user that the problem was recorded.|
| **Exceptions** | 3. If title length exceeds set maximum length, or description exceeds maximum length, or title is blank <br> 3.1 System displays an error <br> 3.2 System returns to step 1. <br> 4. System fails to save problem. <br> 4.1 System displays an error <br> 4.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be saved once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 01.01.01](User-Stories#us-010101) <br> [US 01.01.02](User-Stories#us-010102) <br> [US 01.01.03](https://github.com/CMPUT301F18T19/HADA/wiki/User-Stories#us-010103) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** | |
| **Open Issues** | |


***



| **UCID** | TB-UC-2 |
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
| **Constraints** | If user is offline, system should load the locally stored list. <br> List needs to contain options to edit, delete, and add record to each problem.|
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 01.02.01](User-Stories#us-010201) <br> [US 01.03.01](User-stories#us-010301) <br> [US 01.04.01](User-stories#us-010401) <br> [US 01.05.01](User-stories#us-010501) <br> [US 08.01.01](User-stories#us-080101)|
| **Notes** | |
| **Open Issues** | |