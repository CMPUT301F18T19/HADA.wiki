| **UCID** | UP-UC-1 |
| --- | --- |
| **Use Case Name** | CreateNewUser|
| **Participating Actors** | User (patient or care provider) |
| **Goal** | User creates a new profile |
| **Trigger** | User opens the app for the first time, or was signed out. |
| **Precondition** | User opens the app. |
| **Postcondition** | On success, user is signed in using their userid that they just created. All of their credetials are saved and backed up to a cloud server. |
| **Basic Flow** | 1. System promps user to register as a patient or a care provider. <br> 2. User selects the appropriate option. <br> 3. System prompts user to enter a userID, email address, and phone number. If the user has opted to create a patient account, they are prompted to add body reference images (optional and can be done later). <br> 4. User enters the appropriate information and selects the save option. <br> 5. System ensures the information is valid, and saves the new user profile. The user is automatically logged in. |
| **Exceptions** | 4. User selects the Cancel option. <br> 4.1 System returns to step 1. <br> 5. Information is invalid (userID smaller than 8 characters, or fields have been left blank). <br> 5.1 System displays an error message. <br> 5.2 System returns to step 3.|
| **Qualities** | |
| **Constraints** | |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 03.01.01](User-Stories#us-030101) <br> [US 03.01.02](User-Stories#us-030102) <br> [US 03.01.03](User-Stories#us-030103) |
| **Notes** | |
| **Open Issues** | |
| **Wrtitten By** | Joe, revised by Anders |


***



| **UCID** | UP-UC-2 |
| --- | --- |
| **Use Case Name** | EditContactInfo |
| **Participating Actors** | User (patient or care provider) |
| **Goal** | User can edit the contact info related to their UserID. |
| **Trigger** | User selects edit contact info option. |
| **Precondition** | User has created a profile and is logged in.|
| **Postcondition** | New contact information has been saved. |
| **Basic Flow** | 1. System presents existing contact info and prompts user to change it. <br> 2. User enters new contact information. <br> 3. System validates input, and saves contact information. "Changes Saved" message displayed to user. |
| **Exceptions** |1. System fails to retrieve old info <br> 1.1 System displays error message <br> 1.2 System returns to step 1. <br> 3. System detects invalid input <br> 3.1 System displays error message <br> 3.2 System returns to step 1.  |
| **Qualities** | |
| **Constraints** | User info that has been entered must be valid.|
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 03.02.01](User-Stories#us-030201)|
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe, revised by Anders |

***

| **UCID** | UP-UC-3 |
| --- | --- |
| **Use Case Name** | RetrieveContactInfo |
| **Participating Actors** | User (patient or care provider) |
| **Goal** | User can see contact information when selecting on a userid. |
| **Trigger** | User selects a userid for which they want to see contact information. |
| **Precondition** | User is logged in.|
| **Postcondition** | Contact information for a given userid is shown. |
| **Basic Flow** | 1. System loads contact information for a given userid and displays for the user. |
| **Exceptions** |1. System fails to retrieve contact info <br> 1.1 System displays error message <br> 1.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** |  [US 03.02.01](User-Stories#us-030301)|
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |