# Team Information:
**Team Name:** To The Moon!

**Team Members:** Sundarith Heng, Chaeyeon Seo, Elizabeth Robles, Seunghyun Cho, Luis Arreola

# 1. Introduction


## i. Purpose of the system
The system aims to manage and optimize the supply chain processes, ensuring efficient logistics, data security, and predictive analytics for future consumable needs.

## ii. Scope of the system
The system covers data input, storage, analysis, and predictive modeling. It also ensures data security and privacy while identifying potential supply threshold violations.

## iii. Objectives and success criteria of the project
The primary objective is to enhance supply chain efficiency, ensure data security, and provide accurate predictive analytics. Success will be measured by the system's accuracy, user satisfaction, and security metrics.

## iv. Definitions, acronyms, and abbreviations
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

![EditSave_2023_10_20_17_59_13](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/11033c33-e0f4-4f36-8a5c-a05917fb021f)

![EditSave_2023_10_20_18_03_09](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/93fd18dd-5057-46d1-aae0-b7d6ea596a5c)


## v. References
My SQL for Database: https://dev.mysql.com/doc/refman/8.0/en/database-use.html

## vi. Overview
The system is an evolution of the previous iterations, with enhanced features and functionalities based on user feedback and system evaluations.

***


# 2. Current system
The current system, as detailed in Iteration 2, focuses on data input, storage, and initial predictive modeling. It has sequence diagrams detailing processes like "Ensure Data is Readable" and "Predict Future Consumable Needs."


***

# 3. Proposed system
## i. Overview
The proposed system will build upon the foundation established in Iteration 2, with refinements in predictive modeling, enhanced data security measures, and improved user interfaces.

***

## ii. Functional requirements
* Enhanced data input mechanisms
* Advanced predictive modeling algorithms
* User-friendly dashboards and reports


***

## iii. Non functional requirements

### **a. Usability**
Intuitive user interfaces and dashboards.
* The system will prioritize a user-centric design approach, ensuring that both novice and experienced users can navigate and utilize the platform with ease.
* Using a cloud-based infrastructure will allow for compatibility on both desktop and mobile devices.

### **b. Reliability**
Robust data backup and recovery mechanisms.

* Data will need to be backed up at regular intervals (e.g., daily, weekly).
* Have a recovery mechanism that will have the capability to to recover data from any point in time within a given retention period.

### **c. Performance**
Quick response times and efficient data processing.
* Efficient algorithms and optimization techniques to handle large data sets.

### **d. Supportability**
Comprehensive documentation and user support.


### **e. Implementation**
Modular design for easy updates and scalability. 

* Our system is built on a modular architecture, ensuring that each component or module functions is a discrete unit. This will facilitates ease of maintenance, allowing updates or changes to be made to individual modules without impacting the entire system.
* The system can be easily scaled up or down based on present and future requirements. New modules can be added, or existing ones can be expanded without major overhauls, ensuring that the system remains agile in response to evolving needs.
* Having a modular approach will help ensure upgrades or patches to specific modules can be rolled out independently, leading to shorter downtime and ensuring continuous system availability.

### **f. Interface**
Seamless integration with other systems and platforms


### **g. Packaging**
* The software will be deployed via a cloud-based infrastructure, enabling users to seamlessly access and update data from various locations. This approach ensures adaptability and scalability in response to changing user needs and system demands. 
* Recognizing the criticality and sensitivity of the data being processed, our system should employ end-to-end encryption protocols. This ensures that data remains protected during both transit and at rest, thereby safeguarding against potential breaches and unauthorized access.
* All sensitive information should be shielded at every stage of implementation, from data input to analysis, storage, and retrieval.


### **h. Legal**
**Ensure Secure and Confidential Data Handling:**

* The system must prioritize maintaining user confidentiality, protecting individual and proprietary data from unauthorized access and breaches.

**Software and Licensing Compliance:** 

* Only utilize modules that are licensed under "non-reciprocal" licenses or open-source licensing (e.g., BSD License) to avoid potential legal entanglements.

**Ownership and Intellectual Property:**

* Any tools, graphics, codes, or assets developed for this project should remain as our own intellectual property or be properly licensed for usage.


***

## iv. System models

### a. Scenarios
![Scenario drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/91582838/a8053773-c41c-42e1-a9a7-ba61a1a60710)

* Data Input Scenario: A user inputs ISS data into the system. The system validates the data, ensures its readability, and stores it securely for processing.
* Predictive Analysis Scenario: The system evaluates and refines its predictive model performance based on historical data and user inputs. It then predicts future consumable needs and identifies potential violations of supply thresholds.
* Logistics Challenge Scenario: The system identifies logistics challenges by analyzing data patterns, supply thresholds, and external factors. It then provides recommendations to address these challenges.

### b. Use case model
* Ensure Data is Readable: Validates and processes user input to ensure data consistency and accuracy.
* Predict Future Consumable Needs: Uses predictive modeling to forecast future needs based on historical data and trends.
* Identify Potential Violations of Supply Thresholds: Monitors supply levels and sends alerts or recommendations when thresholds are approached or breached.
* Store Information for Processing: Securely stores data in an encrypted format, ensuring data security and privacy.
* Input ISS Data: Allows users to input data related to inventory and supply chain processes.
* Identify Logistics Challenges: Analyzes data to pinpoint potential logistics issues and provides solutions or recommendations.

![Use case diagram drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/22d5ad73-01d7-4188-8a17-739b9ed15172)



### c. Object model
<img width="831" alt="image29" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/84eef33c-2559-482c-b0d7-76750965109b">


### d. Database Diagram
![Database Diagram drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/adb2966a-d374-4d24-80bc-6faa11b677af)





***


### e. Dynamic model
Data Input Sequence:

<img width="774" alt="image25" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/93609f16-82ce-464a-96ab-83ece428b2d4">

***



Predictive Analysis Sequence:

<img width="674" alt="image11" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/5f7d4213-bc63-465d-8bec-577af13b33c4">

***


Logistics Challenge Sequence:

<img width="695" alt="image6" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/908cecd6-4821-4dca-ae87-4513fc2d0e34">

***



Data Security Sequence:

<img width="664" alt="image13" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/e41d5935-5596-4410-8b29-20a647cb8f9b">

***



Refining Predictive Model Sequence:

<img width="707" alt="image24" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/adc05f3c-cac6-4278-aa83-f39f64b7995d">



### f. User interface—navigational paths and screen mock-ups
* Navigational Paths: User-friendly menus and dashboards that guide users through the system's features and functionalities.
* Screen Mock-ups: Visual representations of the system's user interfaces, detailing layout, design, and user interaction points.

***


# 4. Glossary
* Use Case Model: A type of behavioral diagram in the Unified Modeling Language (UML) that represents the goals of system/actor interactions.
* Object Model: A representation of the objects and classes within a system and their relationships.
* Dynamic Model: A representation of the dynamic behavior of a system over time, often visualized using sequence diagrams, state diagrams, etc.
* UML (Unified Modeling Language): A standardized modeling language used in software engineering for visualizing, specifying, constructing, and documenting the artifacts of a software system.


***

# First Implementation
1. Data Processing Subsystem:

    This subsystem will handle the ingestion, validation, and preprocessing of data.

<img width="573" alt="image27" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/6f329141-68c3-46cd-adbc-8cb92c466ef9">

***

2. Predictive Analysis Subsystem:

    This subsystem will contain algorithms and models for predictive analysis based on the data provided.

<img width="519" alt="image15" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/30a9728c-4af5-4902-a355-5bfcb73a4466">

***

3. Security Subsystem:

    This subsystem will ensure that data is stored, processed, and transmitted securely.

<img width="536" alt="image26" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/c76452c0-8640-427c-90b4-5d1051696859">


***


4. User Interface Subsystem:

    This subsystem will manage the user interface components.

<img width="522" alt="image14" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/282e202a-e5d5-4ab2-b1a0-3756ff3da310">