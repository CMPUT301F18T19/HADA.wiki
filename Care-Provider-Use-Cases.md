| **UCID** | CP-UC-1 |
| --- | --- |
| **Use Case Name** | ViewPatientList |
| **Participating Actors** | Care Provider |
| **Goal** | Care Provider views their patient list |
| **Trigger** | Care provider selects the view patient list option |
| **Precondition** | Care provider is logged in. |
| **Postcondition** | On success, there is a list of patients assigned to the care provider. |
| **Basic Flow** | 1. System displays the list of patients that is assigned to the care provider |
| **Exceptions** | 1. List fails to load <br> 1.1 System displays error message <br> 1.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 06.01.01](User-Stories#us-060101) <br> |
| **Notes** | |
| **Open Issues** | |


***


| **UCID** | CP-UC-1-1 |
| --- | --- |
| **Use Case Name** | AddNewPatient |
| **Participating Actors** | Care Provider |
| **Goal** | Care Provider adds a patient to their patient list |
| **Trigger** | Care provider selects the add new patient option |
| **Precondition** | Care provider knows the user id of the patient. |
| **Postcondition** | On success, a new patient is added to the care providers patient list. |
| **Basic Flow** | 1. System prompts the care provider to type in the user id <br> 2. Care provider types in the user id of the patient <br> 3. System informs the care provider that the patient was added successfully |
| **Exceptions** | 3 User id is not in the list <br> 3.1 System shows appropriate error message to the care provider <br> 3.2 Returns to step 1  |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be saved once network connection has returned. <br> |
| **Includes** | |
| **Extends** | CP-UC-1 | 
| **Related Artifacts** | [US 07.01.01](User-Stories#us-070101) <br> [US 08.01.01](User-Stories#us-08010) <br> |
| **Notes** | |
| **Open Issues** | |


***


| **UCID** | CP-UC-1-2 |
| --- | --- |
| **Use Case Name** | ViewPatientProblems |
| **Participating Actors** | Care Provider |
| **Goal** | Care Provider views a assigned patients problems |
| **Trigger** | Care provider selects the patient from the Patient List |
| **Precondition** | There is at least one patient in the list. |
| **Postcondition** | On success, the patients problem is displayed to the care provider. |
| **Basic Flow** |  1. System displays the problems associate with the patient. |
| **Exceptions** | 1. System fails to load patient problems. <br> 1.1 System returns to step 1.|
| **Qualities** | |
| **Constraints** | |
| **Includes** | |
| **Extends** | CP-UC-1 | 
| **Related Artifacts** | [US 07.01.02](User-Stories#us-070102) <br> |
| **Notes** | |
| **Open Issues** | |


***


| **UCID** | CP-UC-1-2-1 |
| --- | --- |
| **Use Case Name** | AddCommentOnPatientsProblem |
| **Participating Actors** | Care Provider |
| **Goal** | Care provider adds comment record to a problem |
| **Trigger** | Care provider selects the add comment option |
| **Precondition** | The patient has at least one problem to comment on. |
| **Postcondition** | On success, a comment is added to the problem. |
| **Basic Flow** | 1. Care provider selects a patient from the list <br> 2. System displays the list of the patients problems <br> 3. Care provider selects a problem <br> 4. System displays the problem <br> 5. Care provider selects the add comment button <br> 6. System prompts the care provider to type out a comment <br> 7. Care provider types out a comment <br> 8. System prompts care provider to select visibility of comment <br> 9. Care provider selects one option <br> 10. System shows that the comment was added successfully |
| **Exceptions** |  |
| **Qualities** | |
| **Constraints** | If user is offline, the comment should be saved once network connection has returned. <br> |
| **Includes** | |
| **Extends** | CP-UC-1-2 | 
| **Related Artifacts** | [US 07.01.03](User-Stories#us-070103) <br> [US 08.01.01](User-Stories#us-08010) <br> |
| **Notes** | |
| **Open Issues** | |