# Barrios ISS Supply Optimization Project

## 1. Team Information:
**Team Name:** To The Moon!

**Team Members:** Sundarith Heng, Chaeyeon Seo, Elizabeth Robles, Seunghyun Cho, Luis Arreola

## 2. Vision Statement:
The project's mission is to evaluate and provide valuable insights and predictions regarding consumable usage rates, resupply logistics constraints, and the accuracy of previous projections. These insights will be based on various factors, including the ISS vehicle traffic schedule, crew complement, minimum supply thresholds, and historical supply actuals. The ultimate goal is to enhance the efficiency and effectiveness of supply management for the International Space Station (ISS) by leveraging data-driven analysis and predictive modeling.

## 3. Feature List: 
1. **User Authentication and Permissions:** 
    - Secure login mechanism.
    - Configurable user roles and permissions.

2. **Data Import and Integration:**
    - Support for common data formats (e.g., SQL, Excel).
    - Data preprocessing tools for missing values, format inconsistencies, etc.

3. **Data Exploration and Visualization:**
    - Support for visualization of historical trends, patterns, and correlations.
    - Customizable dashboard for data analysts.

4. **Predictive Modeling:**
    - Predict future consumable needs based on historical data.
    - Identify potential supply threshold violations.
    - Forecast logistical challenges and impacts.
    
5. **Data Validation and Clean-Up:**
    - Tools to ensure data is readable and usable.
    - Check for missing values, incorrect formats, and other anomalies.

6. **Refine Usage Rate Assumptions:** 
    - Interactive tools for the client to modify usage rate assumptions.
    - Feedback mechanism for the predictive model to incorporate refined assumptions.


## 4. UML Use Case Diagram: 
![UML Updated drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/052d30fc-515a-4d95-85e8-e5f3761d5b08)

## 5. Key use-cases: 
**Actors:**
* Client - Users of the program. In charge of inputting information as well as validating and cleansing data for use.

* Data Analyst - Individual or algorithm that will be used in interpreting, processing, and analyzing data. They will be used to ensure the data is usable for processing. The data will be used by the predictive modeling algorithm. 

* Predictive Modeling - This algorithmic model will use past and previous data from the database to forecast predictions about future consumable usage and potential supply threshold violations.

* Database - System used to store and manage both historical and forecasted data. This will ensure data is in a central area where it can be used for analysis and reporting. Will be used by the predictive model.

* Email Provider - Will be used to securely login into the system, ensuring no unauthorized use of data.

***

1. **Evaluate Historical Consumable Usage**:
    - **Actor(s)**: Data Analysts, Database
    - **Description**: Analyze data stored in the database to assess past consumption rates. This provides insights into how consumables have been used historically on the ISS, offering a foundation for predictive modeling and further analysis.
  
2. **Ensure Data is Readable**:
    - **Actor(s)**: Data Analysts, Client
    - **Description**: Before any data analysis can occur, it's essential to ensure that the data is in a readable and usable format. This use case involves checking data for missing values, incorrect formats, or any other anomalies that might hinder analysis. This would be checked by the data analysts system and the client to ensure that data is accurate and reliable.
  
3. **Predict Future Consumable Needs**:
    - **Actor(s)**: Data Analysts, Predictive Modeling
    - **Description**: Utilizing the historical data as a base, the predictive model will be used to forecast future consumable needs. This involves identifying which consumables will be required based on past trends and other parameters while looking for potential supply threshold violations.
  
4. **Identify Logistics Challenges**:
    - **Actor(s)**: Data Analysts, Predictive Modeling
    - **Description**: Along with predicting future consumable needs, identifying potential challenges in the upcoming logistics plan using predictive modeling will need to be taken into account when predicting future consumable needs. Both the predictive future consumable needs and identifying logistics challenges will be important to creating an accurate output. This will help identify any logistical challenges that may arise. This could be looking at how consumable usages will be impacted if a resupply mission is delayed.

5. **Identify Potential Violations of Supply Thresholds**:
    - **Actor(s)**: Predictive Modeling
    - **Description**: The predictive model will analyze the forecasted consumable needs against planned resupplies and identify any potential shortages. This use case pinpoints times when the ISS might not have enough of a particular consumable, based on projected usage and planned resupply missions. 
  
6. **Store Information for Processing**:
    - **Actor(s)**: Database
    - **Description**: The database system stores all the necessary data (both historical and forecasted) for analysis. This deals with the functions related to data storage, retrieval, and management to facilitate smooth analysis and reporting. This needs to be correctly setup so that the predictive model can accurately use the data to to make predictions.
  
7. **Input ISS Data**:
    - **Actor(s)**: Client
    - **Description**: The Client is responsible for importing new data into the system. This includes new ISS data or updated records that need to be analyzed. This can include new data about updates in flight plans, consumable usage, changes in crew count, or any other relevant parameter.

8. **Refine Usage Rate Assumptions**:
    - **Actor(s)**: Client
    - **Description**: As data is produced, usage rates may need to be improved or modified in order to ensure data thresholds are accounted for. This ensures the predictive model remain accurate and relevant to current and future scenario.

9. **Ensure Data Security and Privacy**:
    - **Actor(s)**: Database, Client
    - **Description**: The data contains sensitive information that needs to be securely stored. Security is important part of the system and is at the forefront when creating the software. Regular security checks, backups, and audits should be performed to maintain data integrity and confidentiality.

10. **Evaluate and Refine Predictive Model Performance**:
    - **Actor(s)**: Predictive Modeling, Data Analysts
    - **Description**: As more conditions change or data becomes available, the performance of the predictive model needs to be evaluated. Refinements need to be made to ensure models accuracy and relevance. This needs to be an ongoing process that ensures the model stays robust and reliable.

## 6. Sequence Diagrams: 
1. The sequence diagram for the use-case “Evaluate Historical Consumable Usage”:
<img width="578" alt="image16" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/421dc8d5-01fb-4ea3-b4b4-a3e0f4e5be4a">

***

2. The sequence diagram for the use-case “Ensure Data is Readable”:
<img width="570" alt="image4" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/9484137b-cf16-4e0e-b175-10780981f5f8">

***

3. The sequence diagram for the use-case “Predict Future Consumable Needs”:
<img width="574" alt="image12" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/cde8f744-da9d-496b-aeac-9d18095e7c32">

***

4. The Sequence Diagram for "Identify Logistics Challenges":
<img width="575" alt="image7" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/078b22b8-58dd-4b1c-bbd9-60a6b75a7a3e">

***

5. The sequence diagram for the use-case “Identify Potential Violations of Supply Thresholds”:
<img width="577" alt="image13" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/a7b6c857-4947-4d45-a933-c7faa62dbf03">

***

6. The sequence diagram for the use-case “Store Information for Processing”:
<img width="526" alt="image9" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/b717cbec-6b17-4723-945b-bdbf464ad569">

***

7. The sequence diagram for the use-case “Input ISS Data”:
<img width="466" alt="image6" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/40dee83d-9e2f-405a-a207-9b63d260d983">

***

8. The Sequence Diagram for "Refine Usage Rate Assumptions"
<img width="579" alt="image5" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/6712abf1-3083-4757-9a4e-a05c654bf476">

***

9. The Sequence Diagram for "Ensure Data Security and Privacy"
<img width="570" alt="image18" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/ccb4fc51-e787-466c-99bb-fa00df1c9688">

***

10. The Sequence Diagram for "Evaluate and Refine Predictive Model Performance"
<img width="574" alt="image17" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/6d8fb025-c63b-4ee3-9a00-8bf03f2db404">


## 7. Architecture:
<img width="550" alt="image3" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/4bda634e-eac4-4cfc-b956-68bdc72f5681">

## 8. UML Class diagram(s):
<img width="650" alt="image1" src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/babe5e6a-fdc1-4763-b536-4905fe67d600">

## 9. Initial Code
![image19](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/8b3e9983-6830-40ff-a43f-9e21f1582d12)

1. The initial implementation in Python involves the creation of four main classes: Database, PredictiveModeling, UserInterface, and ExternalSystem, each representing a core component of the system. 

2. The Database class focuses on importing and storing data, PredictiveModeling on generating forecasts using specified algorithms, UserInterface on displaying data, and ExternalSystem on retrieving ISS data. 

3. Each class is equipped with methods to perform their respective functionalities, serving as a foundational structure for further development and refinement to meet the specific needs and interactions of the system components.


## 10. Project Timeline:
Timeline Breakdown:
* Initial Code: Define & Test Components (1 week)
* Sequence Diagrams: Refine & Validate Diagrams (1 week)
* Architectural Diagrams: Develop & Validate Diagrams (1 week)
* UML Class Diagrams: Refine & Validate Diagrams (1 week)
* Implementation: Implement & Integrate Components (4 weeks)
* Testing and Validation: Conduct Tests & Address Issues (1 week)
* Final Review: Review & Adjustments (1 week)
