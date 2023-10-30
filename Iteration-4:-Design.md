# Introduction

## Team Information:
**Team Name:** To The Moon!

**Team Members:** Sundarith Heng, Chaeyeon Seo, Elizabeth Robles, Seunghyun Cho, Luis Arreola

## i. Purpose of the system
The purpose of the system is to provide the users with a comprehensive tool for historical data analysis and predictive supply management. Users can compare historical data trends with threshold values gaining insights for informed decision making. The application will employ advanced algorithms to determine when supplies reach critical levels enabling resource optimization.

## ii. Design goals
The primary design goals for our system is to enhance its capabilities and user experience.
1. Predictive Analysis Interface: A refined user interface that allows users to easily input data and view predictive analysis results, ensuring clarity and ease of use.
2. Refined Predictive Model Tools: Enhanced tools for refining predictive models, allowing users to adjust parameters and view different predictive scenarios.
3. Provider Search: A feature that allows users to search for providers or resources within the system, ensuring quick access to essential services.

## iii. Definitions, acronyms, and abbreviations
1. Predictive Analysis (PA): A statistical technique used to identify patterns in historical data to forecast future outcomes.

2. Logistics Challenges (LC): Issues or obstacles related to the management of the flow of resources, such as supply chain disruptions or inventory shortages.

3. Data Security (DS): Measures and protocols implemented to protect data from unauthorized access, breaches, or theft.

4. Refined Predictive Models (RPM): Advanced and optimized algorithms used to improve the accuracy of predictions based on input data

5. ISS: Inventory Supply System

6. RS: Russian

7. US: United States (NASA Side of ISS)

8. USOS: US Orbital Segment

9. O2: Oxygen

10. N2: Nitrogen

11. USOS O2 (kg): Indicates USOS O2 supply on ISS at the time of the report

12. RS O2 (kg): Indicates RS O2 supply on ISS at the time of the report

13. US N2 (kg): Indicates USOS N2 supply on ISS at the time of the report

14. RS N2 (kg): Indicates RS N2 supply on ISS at the time of the report

15. Adjusted O2 (kg): Indicates USOS O2 supply on ISS at the time of the report

16. Adjusted N2 (kg): Indicates USOS O2 supply on ISS at the time of the report

17. Resupply O2 (kg): Indicates O2 that is resupplied by a visiting cargo vehicle

18. Resupply N2 (kg): Indicates N2 that is resupplied by a visiting cargo vehicle

19. Resupply Air (kg): Indicates 80/20 N2/O2 mix air that is resupplied by a visiting cargo vehicle


## iv. References
https://drive.google.com/drive/u/2/folders/1QjZAWA7KyjAwYDQU2jbEDuHuvXdkoxZB

https://dev.mysql.com/doc/refman/8.0/en/database-use.html

## v. Overview
The primary goal of this project is to develop a system that efficiently manages and analyzes data related to resource consumption, logistics challenges, and predictive modeling. The system aims to provide actionable insights, ensuring optimal resource allocation and addressing potential challenges proactively.

# Current software architecture
**_ Presentation Layer:** This layer will handle the user interface and user experience. It will be responsible for displaying data to the user and interpreting the user's commands.

**_Business Logic Layer:** This is where the core processing of the system will occur. It will contain the logic for predictive analysis, logistics challenge identification, data security protocols, and refined predictive model evaluations.

**_Data Access Layer:** This layer will manage the storage, retrieval, and update of data in the system. It will interact with the database and ensure data integrity and security.

**_Database Layer:** A robust relational database system will store all the data related to resource consumption, logistics challenges, and predictive modeling.


# Proposed software architecture
## i. Overview
The System is architecturally designed to be robust, scalable, and modular. The architecture is built upon the principles of separation of concerns and modularity, ensuring each component functions independently while seamlessly integrating with others.

1. Data Input Component: Facilitates the input of ISS data, ensuring data integrity and validation.
2. Predictive Analysis Component: Uses historical data to forecast future needs, leveraging advanced algorithms and models.
3. Logistics Challenge Identifier: Monitors resource levels in real-time, identifying and alerting about potential supply threshold violations.
4. Data Security Module: A dedicated module ensuring that all data transactions are encrypted and secure, prioritizing user privacy and data protection.

## ii. Subsystem decomposition
![Subsystem decomposition drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/1a2a20ab-111e-4763-b1fd-183b7aee2b78)


## iii. Hardware/software mapping
<img width="704" alt="image19" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/63f47327-7804-4f7c-9a47-42a87cac6763">


## iv. Persistent data management
![Database Diagram drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/d140b107-79e2-475f-a885-3ca99cefa5e1)


## v. Access control and security
![ACM drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/77660057/76346667-5b0f-4533-98dc-131f1e48db24)



## vi. Global software control
**Centralized Error Handling:**
* All errors, whether they arise from user input, system operations, or external integrations, are directed to a centralized error-handling module.
* This module categorizes errors, logs them for future analysis, and provides appropriate feedback to the user or system.

**Data Flow Control:**
* A dedicated mechanism ensures that data flows seamlessly between different components of the software.
* It checks for data integrity, manages data transformations, and ensures that data reaches its intended destination without loss or corruption.

**Synchronization & Coordination:**
* In cases where multiple processes or threads are running concurrently, synchronization mechanisms ensure that they operate without conflict.
* Coordination ensures that tasks are executed in the right order, especially when there are dependencies between them.

**State Management:**
* The software maintains a clear understanding of its current state and the state of its various components.
* This aids in providing consistent user experiences, especially in scenarios where the user might return to a previous task or when recovering from interruptions.

**Security Protocols:**
* Global control also encompasses security measures to ensure that all operations are secure.
* This includes authentication, authorization, data encryption, and other security protocols to protect user data and system integrity.

**Feedback Mechanisms:**
* The system provides real-time feedback to users about their actions, ensuring they are always informed.
* This includes success messages, error alerts, and progress indicators.


## vii. Boundary Conditions
### **Startup Boundary Conditions:**
**System Initialization:**

* Upon startup, the system will perform a self-check to ensure all modules and components are functioning correctly.
* Necessary resources, such as memory and database connections, are allocated.

**User Authentication:**
* Before accessing core functionalities, users must be authenticated. The system will prompt for user credentials and verify them against the stored data.

**Data Retrieval:**
* The system will fetch the latest data from the database, ensuring users have up-to-date information right from startup.

**Session Restoration:**
* If a user had an active session during the last system use, the system would offer to restore the session, allowing users to pick up where they left off.

### **Shutdown Boundary Conditions:**
**Data Backup:**
* Before shutting down, the system will back up all recent changes and transactions to the database, ensuring data integrity.

**Resource Deallocation:**
* All allocated resources, such as memory and database connections, are properly deallocated to prevent leaks.

**User Notification:**
* Users will be notified of the impending shutdown and given the option to save their work or delay the shutdown if they're in the middle of critical tasks.

**Error Logging:**
* Any errors or issues encountered during the system's operation will be logged, providing insights for future troubleshooting.

### **Error Boundary Conditions:**
**Error Detection:**
* The system continuously monitors operations and will detect anomalies or errors in real-time.

**User Notification:**
* In the event of an error, users will be promptly notified with a descriptive error message, guiding them on potential corrective actions.

**Recovery Mechanism:**
* The system will attempt to recover from errors automatically, restoring it to a stable state. If auto-recovery isn't possible, users will be guided on manual recovery steps.

**Error Logging:**
* All errors, along with their metadata, will be logged for future analysis and troubleshooting.



# Subsystem services
![UML Class Diagram drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/317eecfd-0b9a-471a-885f-32add1d8cf8c)



# Glossary
* Login: Before logging in, users are not allowed to see the data. There will be no information provided due to the security. Once logged in, they have access to the data and prediction program.
* Create an account: The user needs to verify they have access to the data (for example, through company email)
* Forgot account: The users have to verify themselves through trustable email that is stored in our database.
* Menu: The menu subsystem allows the user access to the tab on the screen.
* Input data: The data needs to be updated continuously for more accurate information. If there is the same data already entered, it will be discarded. If there is a difference between old data and new, it will be overwritten.
* Data prediction model: This is the main system that Barrios wants us to do. When the user requests a data prediction, the program will be calculating the past data and the output (either in table and graphs) will be printed out on the screen.




# Appendix
From now on, there is only a month left before the project ends. In a few weeks we have to combine what we’ve done so far. Communication is essential for that so sharing code is needed. This will be done through GitHub by committing codes.

https://github.com/users/Elizalizkika/projects/2/views/1

![image14](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/ee50467b-dc16-47a7-9012-609cdc3b229e)
