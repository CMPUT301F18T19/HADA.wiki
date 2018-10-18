| **UCID** | CP-UC-1 |
| --- | --- |
| **Use Case Name** | AddNewPatient |
| **Participating Actors** | Care Provider |
| **Goal** | Care Provider adds a patient to their patient list |
| **Trigger** | Care provider selects the add new patient option |
| **Precondition** | Care provider knows the user id of the patient. |
| **Postcondition** | On success, a new patient is added to the care providers patient list. |
| **Basic Flow** | 1. System prompts the care provider to type in the user id <br\>
2. Care provider types in the user id of the patient <br\>
3. System checks for patient in user list <br\>
4. System adds them to the list of patients that the care provider is assigned to <br\>
5. System informs the care provider that the patient was added successfully |
| **Exceptions** | 3 User id is not in the list <br\>
3.1 System shows appropriate error message to the care provider <br\>
3.2 Returns to step 1  |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be saved once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 07.01.01](User-Stories#us-070101) <br> [US 07.01.02](User-Stories#us-070102) <br> [US 07.01.03](https://github.com/CMPUT301F18T19/HADA/wiki/User-Stories#us-070103) <br> |
| **Notes** | |
| **Open Issues** | |