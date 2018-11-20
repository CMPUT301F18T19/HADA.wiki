# Release Planning

## October 22, 2018, Project Part 2
- Specify the detailed use cases for the application.
- Design layout of main user interface.
- Plan major releases that need to be completed by project part 4 and project part 5.
- Define any special terminology in the glossary.


## October 22 - November 2, Project Part 3
Focus on basic functionality.

### Use cases covered:
Task Basics
- TB-UC-1
- TB-UC-2
- TB-UC-2-1
- TB-UC-2-2
- TB-UC-2-3

Record Details
- RD-UC-1
- RD-UC-2

User Profile
- UP-UC-1
- UP-UC-2
- UP-UC-3

Care Provider
- CP-UC-1
- CP-UC-1-1
- CP-UC-1-2
- CP-UC-1-2-1

### User stories covered:
Task Basics
- US 01.01.01
- US 01.01.02
- US 01.01.03
- US 01.02.01
- US 01.03.01
- US 01.04.01

Record Details
- US 02.05.01
- US 02.07.01
- US 02.08.01

User Profile
- US 03.01.01
- US 03.01.02
- US 03.01.03
- US 03.02.01
- US 03.03.01

Patients Assigned
- US 06.01.01

Care Provider
- US 07.01.01
- US 07.01.02
- US 03.01.03

|Function        | Group Member |
|----------------|--------------|
|addUser         |Unassigned    |
|editUser        |Unassigned    |
|addProblem      |Unassigned    |
|editProblem     |Unassigned    |
|delProblem      |Unassigned    |
|viewProblems    |Unassigned    |
|doctorAddComment|Unassigned    |
|doctorPatients  |Unassigned    |
|doctorAddPatient|Unassigned    |
|saveFile        |Unassigned    |
|loadFile        |Unassigned    |


## November 5 - November 20, Project Part 4
Focus on structure.

### Use cases covered:
Geolocation and Maps
- G-UC-1

Searching
- S-UC-1

Record Details
- RD-UC-3
- RD-UC-5

User Profile
- UP-UC-4


### User stories covered:
Task Basics
- US 01.05.01

Record Details
- US 02.01.01
- US 02.02.01
- US 02.03.01
- US 02.06.01

Searching
- US 04.01.01
- US 04.02.01
- US 04.03.01

Offline Behaviour
- US 08.01.01

Photographs
- US 09.01.01
- US 09.01.02
- US 09.03.01

Geolocation and Maps
- US 10.01.01

|Function        | Group Member |
|----------------|--------------|
|addGeoLocation  |Unassigned    |
|addPhoto        |Unassigned    |
|editDate        |Unassigned    |
|editTime        |Unassigned    |
|elasticSearch   |Unassigned    |



## November 26 - November 30 - Project Part 5
Focus on visual aspects

### Use cases covered:
Geolocation and Maps
- G-UC-2
- G-UC-3

Task Basics
 - TB-UC-3

Record Details
- RD-UC-4
- RD-UC-6

### User stories covered:
Record Details
- US 02.04.01
- US 02.09.01
- US 02.10.01

Photographs
- US 09.02.01

Geolocation and Maps
- US 10.02.01
- US 10.03.01

Body-locations
- US 11.01.01
- US 11.02.01
- US 11.03.01
- US 11.04.01

|Use Case        | Group Member |
|----------------|--------------|
|viewGeoLocation |Unassigned    |
|viewDocComment  |Unassigned    |
|viewPhoto       |Unassigned    |
|addBodyLocation |Unassigned    |


## Wow Factor
Not required, but would improve project.<br> 
Data encryption: We can use Java's built-in class <a href=https://docs.oracle.com/en/java/javase/11/docs/api/java.base/javax/crypto/Cipher.html>Cipher</a> to encrypt data locally which will be sent to Elasticsearch. Indexes won't be encrypted but the content that is stored will be and the initialization vector will be randomly generated and stored only locally. By using the Cipher class, we will be able to safely store both patient and care provider data. 







