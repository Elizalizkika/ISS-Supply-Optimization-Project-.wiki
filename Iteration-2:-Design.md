# Barrios ISS Supply Optimization Project

## 1. Team Information:
**Team Name:** To The Moon!

**Team Members:** Sundarith Heng, Chaeyeon Seo, Elizabeth Robles, Seunghyun Cho, Luis Arreola

## 2. Vision Statement:
The project's mission is to evaluate and provide valuable insights and predictions regarding consumable usage rates, resupply logistics constraints, and the accuracy of previous projections. These insights will be based on various factors, including the ISS vehicle traffic schedule, crew complement, minimum supply thresholds, and historical supply actuals. The ultimate goal is to enhance the efficiency and effectiveness of supply management for the International Space Station (ISS) by leveraging data-driven analysis and predictive modeling.

## 3. Feature List: 

## 4. UML Use Case Diagram: 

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


2. The sequence diagram for the use-case “Ensure Data is Readable”:


3. The sequence diagram for the use-case “Predict Future Consumable Needs”:


4. The Sequence Diagram for "Identify Logistics Challenges":


5. The sequence diagram for the use-case “Identify Potential Violations of Supply Thresholds”:


6. The sequence diagram for the use-case “Store Information for Processing”:


7. The sequence diagram for the use-case “Input ISS Data”:


8. The Sequence Diagram for "Refine Usage Rate Assumptions"


9. The Sequence Diagram for "Ensure Data Security and Privacy"



## 7. Architecture:

## 8. UML Class diagram(s):

## 9. Initial Code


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
