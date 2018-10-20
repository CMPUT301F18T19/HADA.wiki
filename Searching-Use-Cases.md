| **UCID** | S-UC-1 |
| --- | --- |
| **Use Case Name** | SearchByKeywords |
| **Participating Actors** | User (Patient or Care Provider) |
| **Goal** | Retrieving problems and/or records with specified matching keywords |
| **Trigger** | User selects Search option |
| **Precondition** | User has keywords they wish to use to search. |
| **Postcondition** | System retrieves problems and records that match the keywords and any specified filters. |
| **Basic Flow** | 1. System prompts user to input keywords. The user is also prompted to choose whether to enable filters for geo-location and body-location. <br> 2. User inputs keywords and makes filter selections. <br> 3. System retrieves problems and records that match the given keywords and filters. <br> 4. System displays the results to the user.|
| **Exceptions** | 3. No matches are found <br> 3.1 System displays "no matches found" message. <br> 3.2 System returns to step 1. |
| **Qualities** |  |
| **Constraints** | If user is a patient, the user should have access to their own problems and records. <br> If user is a care provider, the care provider should have access to all their patients problems and records. |
| **Includes** |  |
| **Extends** |  | 
| **Related Artifacts** | [US 04.01.01](User-Stories#US-040101) <br> [US 04.02.01](User-Stories#US-040201) <br> [US 04.03.01](User-Stories#US-040301) |
| **Notes** | |
| **Open Issues** | |
|**Written By** | Anders |