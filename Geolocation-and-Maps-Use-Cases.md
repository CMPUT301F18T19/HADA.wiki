| **UCID** | G-UC-1 |
| --- | --- |
| **Use Case Name** | PatientAddGeoToRecord |
| **Participating Actors** | Patient |
| **Goal** | Patient sets the geographic location of a record. |
| **Trigger** | Patient selects Set Location option when viewing a record. |
| **Precondition** | Patient knows the location of the record and is viewing the correct one.|
| **Postcondition** | System informs patient that the location has been set. |
| **Basic Flow** | 1. System prompts patient to select location on a map. <br> 2. Patient selects the desired location. <br> 3. System saves location to record and informs patient that the location has been set. |
| **Exceptions** | |
| **Qualities** |  |
| **Constraints** | If patient is offline, a selected location should save locally and push changes to the server once connection is regained. |
| **Includes** |  |
| **Extends** |  | 
| **Related Artifacts** | [US 10.01.01](User-Stories#US-100101) <br> [US 08.01.01](User-Stories#US-080101) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |

***

| **UCID** | G-UC-2 |
| --- | --- |
| **Use Case Name** | ViewRecordGeoOnMap |
| **Participating Actors** | User (patient or care provider) |
| **Goal** | User views the location of a record on a map. |
| **Trigger** | User selects the View Location on Map option when viewing a record. |
| **Precondition** | User is currently viewing the record that they wish to view the record for.|
| **Postcondition** | System displays location on a map. |
| **Basic Flow** | 1. System displays location on a map for the user. |
| **Exceptions** | 1. Location saved is inavlid or corrupt <br> 1.1 System displays error message and returns to previous menu |
| **Qualities** |  |
| **Constraints** | |
| **Includes** |  |
| **Extends** |  | 
| **Related Artifacts** | [US 10.02.01](User-Stories#US-100201) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |

***

| **UCID** | G-UC-3 |
| --- | --- |
| **Use Case Name** | ViewMapOfRecords |
| **Participating Actors** | User (patient or care provider) |
| **Goal** | User views a map displaying all locations for a given problem. |
| **Trigger** | User selects the View Locations option while viewing a problem. |
| **Precondition** | User is currently viewing the problem for which they would like to see the map.|
| **Postcondition** | System displays the map. |
| **Basic Flow** | 1. System displays map of all recorded locations for a given problem. |
| **Exceptions** | 1. System fails to load location <br> 1.1 System skips displaying this location and continues |
| **Qualities** |  |
| **Constraints** | |
| **Includes** |  |
| **Extends** |  | 
| **Related Artifacts** | [US 10.03.01](User-Stories#US-100301) |
| **Notes** | |
| **Open Issues** | |
| **Written By** | Anders |