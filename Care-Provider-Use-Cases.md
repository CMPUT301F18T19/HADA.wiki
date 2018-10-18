| **UCID** | CP-UC-1 |
| --- | --- |
| **Use Case Name** | FILL OUT ALL FIELDS INCLUDING THIS ONE |
| **Participating Actors** | Patient |
| **Goal** | Patient adds a new problem |
| **Trigger** | Patient chooses the Add Problem option |
| **Precondition** | Patient knows of the problem, the date started, and can provide a description. |
| **Postcondition** | On success, patient is informed that problem has been saved. |
| **Basic Flow** | 1. System prompts patient to add title, date started, and brief description. <br> 2. Patient enters required information. <br> 3. Patient chooses Save option. <br> 4. System saves the problem. <br> 5. System informs user that the problem was recorded.|
| **Exceptions** | 3. If title length exceeds set maximum length, or description exceeds maximum length, or title is blank <br> 3.1 System displays an error <br> 3.2 System returns to step 1. <br> 4. System fails to save problem. <br> 4.1 System displays an error <br> 4.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be saved once network connection has returned. <br> Title maximum length must be at least 30 characters. <br> Description maximum length must be at least 300 characters. |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 07.01.01](User-Stories#us-070101) <br> [US 07.01.02](User-Stories#us-070102) <br> [US 07.01.03](https://github.com/CMPUT301F18T19/HADA/wiki/User-Stories#us-070103) <br> |
| **Notes** | |
| **Open Issues** | |