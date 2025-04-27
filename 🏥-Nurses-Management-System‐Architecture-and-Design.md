# Architecture
![](https://github.com/Mohasalyan/mate-yehuda/blob/main/wiki_images/NurseLayers.png)
## Client Layer
###  Purpose: 
Represents the user interface and client-side components that interact with the application.
###  Components:
  Nurse: The primary user in the system, performing tasks such as managing veteran records, conducting daily tests, viewing medications, and 
  handling follow-up tasks.

  Devices:
* Mobile Browsers: Allows access to the system from mobile devices.
* Websites: The application is accessible via website browsers as well.

### Interaction:
The Client Layer sends requests to the Access Layer, where the Nurse interacts with the system.

## Access Layer
### Purpose:
 Acts as the intermediary between the Client Layer and the Service Layer.
### Components:
Login: The entry point for the Nurse. After entering valid credentials, the Nurse gains access to the system's functionalities.
### Interaction:
 The Access Layer handles the user authentication, routes requests, and ensures secure communication between the client-side (Nurse) and the core application logic in the Service Layer.

## Service Layer
### Purpose:
 Contains the business logic and core functionality of the application.
### Components:

* Daily Tests Management: The nurse can record and manage daily test results for veterans, including vital signs and other health-related metrics.

* Manage Follow-Up List: The nurse can maintain a list of veterans who require follow-up care or additional monitoring.

* View Daily Medicine List: Allows the nurse to view daily medication schedules for veterans.

* Manage Veteran Folders: Enables the nurse to handle veteran records, register new veterans, update details, and categorize veterans as active or inactive.

* Mini-Mental Veteran Management: The nurse can administer and review Mini-Mental Evaluation Tests to assess the cognitive health of veterans.

### Interaction:
 The Service Layer processes requests from the Access Layer, performs the necessary business logic (e.g., adding test results or updating veteran records), and then communicates with the Database Layer to store or retrieve data.

## Database Layer
### Purpose:
 The storage layer, where all the application data is stored and managed.
### Components:
Firebase: This is the database solution used for persisting data in real-time. It stores data such as veteran records, test results, medications, follow-up schedules, and more.
### Interaction:
 The Service Layer communicates with the Database Layer to read and write data. For example, when a nurse records a test result, it is stored in Firebase and can be retrieved later.

## Data Flow
1. User (Nurse) interacts with the system via the Client Layer.
2. The Client Layer communicates requests to the Access Layer (e.g., login).
3. Upon successful login, the Access Layer routes the request to the appropriate service in the Service Layer (e.g., Daily Tests Management).
4. The Service Layer processes the request and fetches or stores data in the Database Layer (Firebase).
5. After processing, the Service Layer sends the results back to the Client Layer for display.


# Design
![](https://github.com/Mohasalyan/mate-yehuda/blob/main/wiki_images/NurseDiagram.png)
The system is divided into several core classes that represent entities and actions within the system.

## Veteran
The Veteran class represents a veteran in the system, holding personal and medical data.
### Attributes:
* `veteran_id`: Unique identifier for each veteran.
* `name`: Name of the veteran.]
* `DOB`: Date of birth of the veteran.
* `medicalHistory`: Records of the veteran's medical history.
* `allergies`: Any allergies the veteran may have.
### Methods:
* `viewMedicalHistory()`: Returns the veteran's medical history.
* `addMedicalRecord(record: String)`: Adds a medical record to the veteran's profile.

## TestRecord
The TestRecord class is used to store the results of the daily tests performed on the veteran.
### Attributes:
* `test_id`: Unique identifier for the test.
* `test_date`: Date the test was performed.
* `vital_signs`: The test results (e.g., blood pressure, temperature).
* `veteran_id`: Link to the Veteran being tested.
* `nurse_id`: Link to the Nurse administering the test.
### Methods:
* `addTestResult(vital_signs: String)`: Adds a new test result for the veteran.
* `getTestHistory()`: Retrieves the history of tests for the veteran.

## Medication
The Medication class represents medications prescribed to veterans by the nurse.
### Attributes:
* `med_id`: Unique identifier for the medication.
* `med_name`: Name of the medication.
* `dosage`: Dosage of the medication.
* `veteran_id`: Link to the Veteran receiving the medication.
* `prescribed_by`: Link to the Nurse who prescribed the medication.
### Methods:
* `assignMedication(med_name: String, dosage: String)`: Assigns a medication to a veteran.
* `getMedicationSchedule()`: Retrieves the veteran's medication schedule.

## FollowUp
The FollowUp class stores the follow-up care details for veterans who need additional monitoring.
### Attributes:
* `followup_id`: Unique identifier for the follow-up record.
* `veteran_id`: Link to the Veteran requiring follow-up care.
* `nurse_id`: Link to the Nurse handling the follow-up.
* `date`: The date the follow-up is scheduled for.
* `details`: Any specific details related to the follow-up.
### Methods:
* `addFollowUp(date: Date, details: String)`: Adds a follow-up record for the veteran.
* `viewFollowUp()`: Views the follow-up record for the veteran.

##  MiniMentalTest
The MiniMentalTest class tracks the cognitive evaluation tests (Mini-Mental State Examination) for veterans.
### Attributes:
* `test_id`: Unique identifier for the cognitive test.
* `veteran_id`: Link to the Veteran being tested.
* `score`: The score from the test (e.g., cognitive function score).
* `test_date`: The date the test was administered.
### Methods:
* `addTestResults(score: Integer)`: Records the test results.
* `getTestResults()`: Retrieves the results of the test for the veteran.

## User (Nurse)
The User class represents the Nurse performing various actions in the system, such as administering tests, prescribing medications, and handling follow-ups.
### Attributes:
* `nurse_id`: Unique identifier for each nurse.
* `name`: Name of the nurse.
* `email`: Email of the nurse.
* `password`: The nurse's password (hashed).
* `loggedIn`: Boolean representing the nurse's login status.
### Methods:
* `login(username: String, password: String)`: Authenticates the nurse.
* `logout()`: Logs the nurse out of the system.

## Relationships Between Classes
The system uses one-to-many relationships between the User (Nurse) class and the other classes:
* A User (Nurse) can manage multiple `Veteran`, `TestRecord`, `Medication`, `FollowUp`, and `MiniMentalTest` entries.
* A Veteran can have multiple `TestRecord`, `Medication`, `FollowUp`, and `MiniMentalTest` records associated with them.

## How the System Works
1. **Authentication**: The Nurse logs into the system via the User class, using valid credentials. This provides access to the system's features.
2. **Veteran Management**: The Nurse can manage Veterans by updating their medical records, assigning medications, scheduling follow-ups, and administering tests.
3. **Daily Tests**: The Nurse records TestRecords for the Veterans, such as vital signs (e.g., blood pressure).
4. **Medications and Follow-Ups**: The Nurse assigns medications and monitors follow-up care for the Veterans to ensure continued health management.
5. **Mini-Mental Evaluation**: The Nurse conducts cognitive evaluations on the Veterans and records the results in the MiniMentalTest class.

## Data Flow
1. **Login**: The User (Nurse) logs into the system.
2. **Veteran Interaction**: The Nurse interacts with Veterans, creating records for tests, medications, and follow-ups.
3. **Test Results**: The system stores test results, medications, and follow-up care in the database for future review or updates.
4. **Data Access**: The system retrieves the necessary information whenever the Nurse needs to view or update any veteran's data.