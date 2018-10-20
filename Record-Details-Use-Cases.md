| **UCID** | RD-UC-1 |
| --- | --- |
| **Use Case Name** | AddNewRecord |
| **Participating Actors** | Patient |
| **Goal** | Patient adds a new record |
| **Trigger** | Patient chooses the Add record option while viewing a problem |
| **Precondition** | Patient knows of the problem. |
| **Postcondition** | On success, patient is informed that record has been saved, and the list of records is updated. |
| **Basic Flow** | 1. Patient selects add record option. <br>2.The patient then has an option to add a photo, title, comment, and geo-location. <br> 3. Patient may enter the optional information. <br> 4. Patient chooses Save option. <br> 5. System saves the record. <br> 6. System informs user that the record was saved.|
| **Exceptions** | 2. If photo fails to take/errors out. <br> 3.1 System displays an error <br> 3.2 System returns to step 1. <br> 5. System fails to save record. <br> 5.1 System displays an error <br> 5.2 System returns to step 1. |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be synced to server once network connection has returned.  |
| **Includes** | |
| **Extends** | TB-UC-2-3 | 
| **Related Artifacts** |[US 02.02.01](User-Stories#us-020201) <br> [US 02.03.01](User-Stories#us-020301) <br>[US 02.04.01](User-Stories#us-020401) <br>[US 02.05.01](User-Stories#us-020501) <br> [US 02.06.01](User-Stories#us-020601) <br> [US 02.08.01](User-Stories#us-020801) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe|


***


| **UCID** | RD-UC-2 |
| --- | --- |
| **Use Case Name** | ViewRecord |
| **Participating Actors** | Patient |
| **Goal** | Patient can browse details for a  record. |
| **Trigger** | Patient chooses a record from the list of records. |
| **Precondition** | Patient knows of the problem, has created a record for that problem. |
| **Postcondition** | |
| **Basic Flow** | 1. System displays the list of records <br>2. Patient selects a specific record <br>3. System displays all available information and photos from that record.|
| **Exceptions** | 1. System fails to load list<br> 1.1 System displays error message<br> 1.2 System returns to step 1 to retry. <br>3. Details fail to load <br> 3.1 Systen displays error message. <br> 3.2 System returns to step 1.|
| **Qualities** | |
| **Constraints** | If user is offline, system should load the locally stored list. List needs to contain options to edit, delete, and add a record.  |
| **Includes** | |
| **Extends** | TB-UC-2-3 | 
| **Related Artifacts** | [US 02.01.01](User-Stories#us-020101) <br> [US 02.02.01](User-Stories#us-020201) <br>[US 02.03.01](User-Stories#us-020301) <br>[US 02.04.01](User-Stories#us-020401) <br>[US 02.05.01](User-Stories#us-020501) <br>[US 02.06.01](User-Stories#us-020601) <br>[US 02.08.01](User-Stories#us-020801)|
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe|


***


| **UCID** | RD-UC-3 |
| --- | --- |
| **Use Case Name** | AddPhotosToRecord |
| **Participating Actors** | Patient |
| **Goal** | Patient adds photo/s to record. |
| **Trigger** | Patient chooses add photo button while viewing record. |
| **Precondition** | Patient knows of the problem, has created a record for that problem. |
| **Postcondition** | Photo/s appear in the record file. |
| **Basic Flow** | 1. Patient selects a record <br>2. Patient selects add photos option <br> 3. System propmt patient to take/select photos <br>4.If previous photo record exists, it is displayed to help patient take consistent photos.<br>5. Patient takes/selects photos <br>6. System prompts to confirm <br>7. System inform of success|
| **Exceptions** | 3. Camera/photo library failed to load <br>3.1 System notifies of error <br>3.2 returns to step 2 <br>6. Fails to save photos<br>6.1 Sytsem informs of error <br>6.2 return to step 2 |
| **Qualities** | |
| **Constraints** | Each photo must be no more than 65536 bytes in size. <br>Can select/take up to ten photos. <br>If user is offline, system should load the locally stored list. List needs to contain options to edit, delete, and add a record.  |
| **Includes** | |
| **Extends** | TB-UC-2-3 | 
| **Related Artifacts** | [US 02.06.01](User-Stories#us-020601) <br>[US 02.09.01](User-Stories#us-020901) <br>[US 09.01.01](User-Stories#us-090101) <br> [US 09.01.02](User-Stories#us-090102) <br> |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe|


***


| **UCID** | RD-UC-4 |
| --- | --- |
| **Use Case Name** | ViewPhotosInRecord |
| **Participating Actors** | Patient and care provider |
| **Goal** | Patient/CP views a photo that is in a record.  |
| **Trigger** | Patient/CP selects a photo from a record. |
| **Precondition** | Patient knows of the problem, has created a record for that problem, and has added photos to the record. |
| **Postcondition** | Photo is blown up to fill screen.|
| **Basic Flow** | 1. Patient selects a record <br>2. Patient selects a photo from the record <br>3. Photo is blown up to size of screen|
| **Exceptions** | 1.Record details fail to load <br>1.1 System notifies of error <br>1.2 returns to step 1 <br> |
| **Qualities** | |
| **Constraints** | Each photo must be no more than 65536 bytes in size. |
| **Includes** | |
| **Extends** | TB-UC-2-3 | 
| **Related Artifacts** | [US 02.06.01](User-Stories#us-020601) <br>[US 09.02.01](User-Stories#us-090201) <br> [US 09.03.01](User-Stories#us-090301) <br> |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Joe|

***

| **UCID** | RD-UC-5 |
| --- | --- |
| **Use Case Name** | PatientAddProblemBodyLocation |
| **Participating Actors** | Patient |
| **Goal** | Patient has a point location on a body-location photo |
| **Trigger** | Patient selects the add point location option |
| **Precondition** | Patient knows the location on the body where their problem is |
| **Postcondition** | A point (pin) is placed on the body-location photo where the problem is |
| **Basic Flow** | 1. Patient selects the add point location option <br> 2. System brings up the body-location photos and prompts the patient to select a location <br> 3. Patient selects the location <br> 4. System displays a success message |
| **Exceptions** | 2. System fails to bring up body-location photos <br> 2.1 System displays appropriate error message <br> System returns to step 1 <br> 4. System fails to save point location <br> 4.1 System displays appropriate error message <br> 4.2 System returns to step 1 |
| **Qualities** | |
| **Constraints** | If user is offline, the record should be synced to server once network connection has returned. |
| **Includes** | |
| **Extends** | RD-UC-1 | 
| **Related Artifacts** | [US 02.04.01](User-Stories#us-020401) <br> [US 11.02.01](User-Stories#us-110201) <br> [US 08.01.01](User-Stories#us-080101) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Chris |


***


| **UCID** | RD-UC-6 |
| --- | --- |
| **Use Case Name** | PatientViewProblemBodyLocation |
| **Participating Actors** | Patient |
| **Goal** | Patient views fullsize image of body-location photos with a point where the problem is. |
| **Trigger** | Patient selects the body-location photo |
| **Precondition** | A point has been placed on the body-location photo |
| **Postcondition** | The body-location photo is blown up to fullsize |
| **Basic Flow** | 1. Patient selects the body-location photo <br> 2. System blows up the body-location photo to fullsize |
| **Exceptions** | 2. System cannot load the fullsize body-location photo <br> 2.1 System displays appropriate error message <br> 2.2 System returns to step 1 |
| **Qualities** | |
| **Constraints** | |
| **Includes** | |
| **Extends** | | 
| **Related Artifacts** | [US 11.04.01](User-Stories#us-110401) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Chris |