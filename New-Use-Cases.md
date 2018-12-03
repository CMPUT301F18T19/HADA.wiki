| **UCID** | N-UC-1 |
| --- | --- |
| **Use Case Name** | GetShortCode |
| **Participating Actors** | Patient |
| **Goal** | Patient retrieves the ShortCode generated for them to share and log in with. |
| **Trigger** | Patient selects "View ShortCode" on user settings screen. |
| **Precondition** | Patient is logged into an account. |
| **Postcondition** | On success, patient is shown their ShortCode. |
| **Basic Flow** | 1. System loads ShortCode and displays for user.|
| **Exceptions** |  |
| **Qualities** | |
| **Constraints** | ShortCode must be 6 characters. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 03.05.01](New-User-Stories#us-030501) <br> [US 03.06.01](New-User-Stories#us-030601) <br> [US 03.07.01](New-User-Stories#us-030701) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |

| **UCID** | N-UC-2 |
| --- | --- |
| **Use Case Name** | AddOrEditBodyLocationImages |
| **Participating Actors** | Patient |
| **Goal** | Patient adds new body location reference images. |
| **Trigger** | Patient selects "Add/Edit BodyLocation" option|
| **Precondition** | Patient is logged into an account. |
| **Postcondition** | On success, a success message is shown to the user. |
| **Basic Flow** | 1. System prompts user to select body location. <br> 2. User taps the appropriate location. <br> 3. System prompts user to take front and back images. <br> 4. User takes the images. <br> 5. System displays the images back and prompts user to label them if they wish, and to save them. <br> 6. User selects save.|
| **Exceptions** | 5. User selects "retake". <br> 5.1 System returns to 3.|
| **Qualities** | |
| **Constraints** | BodyLocation images must be stored locally. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 11.05.01](New-User-Stories#us-110501) <br> [US 11.06.01](New-User-Stories#us-110601) <br> [US 11.07.01](New-User-Stories#us-110701) <br> [US 11.08.01](New-User-Stories#us-110801) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |

| **UCID** | N-UC-3 |
| --- | --- |
| **Use Case Name** | RemoveBodyLocationImages |
| **Participating Actors** | Patient |
| **Goal** | Patient removes body location reference images. |
| **Trigger** | Patient selects "Remove BodyLocation" option|
| **Precondition** | Patient is logged into an account. |
| **Postcondition** | On success, a success message is shown to the user. |
| **Basic Flow** | 1. System prompts user to select body location. <br> 2. User taps the appropriate location. <br> 3. System prompts user to delete body location images. <br> 4. User confirms deletion. <br> 5. System deletes the images.|
| **Exceptions** | 3. User selects "cancel". <br> 3.1 System returns to previous screen.|
| **Qualities** | |
| **Constraints** | BodyLocation images must be stored locally. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 11.09.01](New-User-Stories#us-110901) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |