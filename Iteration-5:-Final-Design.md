# System Design Document (SDD)

## Introduction
### i. Purpose of the system:

The purpose of the system is to provide the users with a comprehensive tool for historical data analysis and predictive supply management. Users can compare historical data trends with threshold values gaining insights for informed decision making. The application will employ advanced algorithms to determine when supplies reach critical levels enabling resource optimization.

### ii. Design goals:
The primary design goals for our system is to enhance its capabilities and user experience.

1. Predictive Analysis Interface: A refined user interface that allows users to easily input data and view predictive analysis results, ensuring clarity and ease of use.
    
 2. Refined Predictive Model Tools: Enhanced tools for refining predictive models, allowing users to adjust parameters and view different predictive scenarios.
    
   3. Provider Search: A feature that allows users to search for providers or resources within the system, ensuring quick access to essential services.
 


### iii. Definitions, acronyms, and abbreviations:

* Predictive Analysis (PA): A statistical technique used to identify patterns in historical data to forecast future outcomes.
* Logistics Challenges (LC): Issues or obstacles related to the management of the flow of resources, such as supply chain disruptions or inventory shortages.
* Data Security (DS): Measures and protocols implemented to protect data from unauthorized access, breaches, or theft.
* Refined Predictive Models (RPM): Advanced and optimized algorithms used to improve the accuracy of predictions based on input data
* ISS: Inventory Supply System
* RS: Russian
* US: United States (NASA Side of ISS)
* USOS: US Orbital Segment
* O2: Oxygen
* N2: Nitrogen
* USOS O2 (kg): Indicates USOS O2 supply on ISS at the time of the report
* RS O2 (kg): Indicates RS O2 supply on ISS at the time of the report
* US N2 (kg): Indicates USOS N2 supply on ISS at the time of the report
* RS N2 (kg): Indicates RS N2 supply on ISS at the time of the report
* Adjusted O2 (kg): Indicates USOS O2 supply on ISS at the time of the report
* Adjusted N2 (kg): Indicates USOS O2 supply on ISS at the time of the report
* Resupply O2 (kg): Indicates O2 that is resupplied by a visiting cargo vehicle
* Resupply N2 (kg): Indicates N2 that is resupplied by a visiting cargo vehicle
* Resupply Air (kg): Indicates 80/20 N2/O2 mix air that is resupplied by a visiting cargo vehicle


### iv. References

https://drive.google.com/drive/u/2/folders/1QjZAWA7KyjAwYDQU2jbEDuHuvXdkoxZB
https://dev.mysql.com/doc/refman/8.0/en/database-use.html


### v. Overview

The primary goal of this project is to develop a system that efficiently manages and analyzes data related to resource consumption, logistics challenges, and predictive modeling. The system aims to provide actionable insights, ensuring optimal resource allocation and addressing potential challenges proactively.

# Proposed software architecture
### i. Overview

The System is architecturally designed to be robust, scalable, and modular. The architecture is built upon the principles of separation of concerns and modularity, ensuring each component functions independently while seamlessly integrating with others.

1. Data Input Component: Facilitates the input of ISS data, ensuring data integrity and validation.
2. Predictive Analysis Component: Uses historical data to forecast future needs, leveraging advanced algorithms and models.
3. Logistics Challenge Identifier: Monitors resource levels in real-time, identifying and alerting about potential supply threshold violations.
4. Data Security Module: A dedicated module ensuring that all data transactions are encrypted and secure, prioritizing user privacy and data protection.



### ii. Subsystem decomposition
![Subsystem decomposition drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/6b59c7dd-4a94-4c90-b4c1-694eb50fd94e)

### iii. Hardware/software mapping

### iv. Persistent data management
![278910422-d140b107-79e2-475f-a885-3ca99cefa5e1](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/5cd576b7-113d-4f43-9b4b-c51287eac6cf)

**Users**
* Users table will be used to login to the app with their email / username. 
* The users table will keep track of the permissions level the user has which will be a foreign key from the Permission Level table.

**Password Table**
* Will be used to store users password which will connect to the users table having their username as a foreign key.
* No two users will have the same username ensuring that usernames cannot be mixed up.

**Permission Level**
* Store the users permission level for the app, this can mean that some users may only look at data while others can edit and add data depending on their permission level.
* The username will be the foreign key that comes from the users table specifically the Username column.

**US Water Use**
* This table stores the overall water usage for the NASA side of the space station.
* The table stores how much water is currently on bored, how much was brought from a resupply, and how much water use is predicted to be used.
* This table has a foreign key from the Threshold limits tables that stores the threshold value for water use in the water limit column in the US water use table.

**Russian Water Use**
* This table stores the overall water usage for the Russian side of the space station.
* The table stores how much water is currently being used by different parts of the Russian side of the vehicle. 
* This table has a foreign key from the Threshold limits tables that stores the threshold value for water use in the water limit column in the US water use table.

**Threshold Limit**
* This table holds the limits for how much of a supplies should be on board the space station at all times.
* These values are used to ensure their is always certain supplies like food or water on the space station to ensure astronauts will not go thirsty of hungry. 
* These limits are important when calculating predictions for future space mission to the ISS. 

**Crew Flight Plan**
* This table holds the schedule for who will be onboard a ship to the ISS as well as where they are from.

**ISS Flight Plan**
* This table hold the schedule for when previous or future mission to the station will happen. 
*It keeps track of the vehicle name, where it will be docking on the ISS, as well as other information about the mission.

**Gas Consumption**
* This table holds how much Oxygen and Nitrogen the Russian and NASA side use.
* It takes into account how much they have after a resupply, keeping track of each resupply.
* This table has a foreign key from the Threshold limits tables that stores the threshold value for gas.


**Consumable Stored Items**
* This table holds the most information about any and all items aboard the space station. This keeps track of where it is stored as well the attributes of the item.
* The table connects to the ISS Flight Plan to help show which vehicle it came from and when the item arrived on the ISS.


All tables above are connected thorough the date as each part was brought with other items to the station. 



### v. Access control and security

### vi. Global software control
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


### vii. Boundary conditions
### Startup Boundary Conditions:
**System Initialization:**
* Upon startup, the system will perform a self-check to ensure all modules and components are functioning correctly.
* Necessary resources, such as memory and database connections, are allocated.

**User Authentication:**
* Before accessing core functionalities, users must be authenticated. The system will prompt for user credentials and verify them against the stored data.

**Data Retrieval:**
* The system will fetch the latest data from the database, ensuring users have up-to-date information right from startup.

**Session Restoration:**
* If a user had an active session during the last system use, the system would offer to restore the session, allowing users to pick up where they left off.

**Data Backup:**
* Before shutting down, the system will back up all recent changes and transactions to the database, ensuring data integrity.

**Resource Deallocation:**
* All allocated resources, such as memory and database connections, are properly deallocated to prevent leaks.

**User Notification:**
* Users will be notified of the impending shutdown and given the option to save their work or delay the shutdown if they're in the middle of critical tasks.

**Error Logging:**
* Any errors or issues encountered during the system's operation will be logged, providing insights for future troubleshooting.

### Error Boundary Conditions:
**Error Detection:**
* The system continuously monitors operations and will detect anomalies or errors in real-time.

**User Notification:**
* In the event of an error, users will be promptly notified with a descriptive error message, guiding them on potential corrective actions.

**Recovery Mechanism:**
* The system will attempt to recover from errors automatically, restoring it to a stable state. If auto-recovery isn't possible, users will be guided on manual recovery steps.

**Error Logging:**
* All errors, along with their metadata, will be logged for future analysis and troubleshooting.


# Subsystem services
![Subsystem services drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/08af4619-d195-429c-99ab-6325b5b27713)


# Implementation
* Prediction Model: Makes predictions using the information from the database:  |   Developer: Sun, Chaeyeon 
* User Interface: What the user will interact with to edit and produce results from predictive model: | Developer: Elizabeth, Seunghyun 
* Database: Stores all ISS consumables and stores user information:          |      Developer: Luis


### User Information |  Developers: Seunghyun Cho
* Contains all necessary components for user profiles, authentication and user access management.
-User Profiles
	Register.php 
-Authentication
	Login.php  
-User Access
	Config.php  


### User Interface | Developers: Elizabeth Robles
* Handles user interface components and modules.
	Index.html  
	Styles.css   
	scripts.js 
	View_refined_results.js  


### Process Layer | Developers: Sundarith Heng, Chaeyeon Seo
* Involves processing and analyzing data.
-Predictive Analysis 
	predict_Future_Needs.py
-Evaluate Data
	filter_data.py
        accuracy_of_data.py


### Import Data Layer. | Developers: Luis Arreola
* Deals with importing, validating and cleansing data.
-Cleanse Data 
	formatDate.py
	selectColumn.py
-Validate Data
        validateData.py


### Examination Layer | Developers: Sundarith Heng, Chaeyeon Seo, Luis Arreola, Seunghyun Cho Elizabeth Robles
* Examines data for threshold violations and refines data.
-Threshold Violations 
	monitorSupplyLevels.py
-Refine Data
	editThresholds.py
	



# Glossary
* Login: Before logging in, users are not allowed to see the data. There will be no information provided due to the security. Once logged in, they have access to the data and prediction program.
* Create an account: The user needs to verify they have access to the data (for example, through company email)
* Forgot account: The users have to verify themselves through trustable email that is stored in our database.
* Menu: The menu subsystem allows the user access to the tab on the screen.
* Input data: The data needs to be updated continuously for more accurate information. If there is the same data already entered, it will be discarded. If there is a difference between old data and new, it will be overwritten.
* Data prediction model: This is the main system that Barrios wants us to do. When the user requests a data prediction, the program will be calculating the past data and the output (either in table and graphs) will be printed out on the screen.


# Appendix: **Project Plan**

As the deadline approaches, we are focused on integrating the different parts together now and making sure they work together well. We are finishing any front end or back end procedure's that need to be finished in order to start integration of all parts. We will then focus on ensuring the program runs correctly and debug any issues that may arise. 

![278935301-ee50467b-dc16-47a7-9012-609cdc3b229e](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/4ad3bbf1-7c26-4763-a007-395d73c88793)

