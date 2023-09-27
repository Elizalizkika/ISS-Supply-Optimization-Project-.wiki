# Barrios ISS Supply Optimization Project

## 1. Team Information:
**Team Name:** To The Moon!

**Team Members:** Sundarith Heng, Chaeyeon Seo, Elizabeth Robles, Seunghyun Cho, Luis Arreola

## 2. Vision Statement:
The project's mission is to evaluate and provide valuable insights and predictions regarding consumable usage rates, resupply logistics constraints, and the accuracy of previous projections. These insights will be based on various factors, including the ISS vehicle traffic schedule, crew complement, minimum supply thresholds, and historical supply actuals. The ultimate goal is to enhance the efficiency and effectiveness of supply management for the International Space Station (ISS) by leveraging data-driven analysis and predictive modeling.

## 3. Feature List:
1. User Authentication and Permissions:
Ensure secure access to the application by implementing user authentication and role-based permissions. Different users or groups may have different levels of access and capabilities.
2. Data Import and Integration:
The app should allow users to import and integrate the provided data sets including ISS Inventory Management System (IMS) data and ISS Flight Plan data. It should support common data formats and provide options for data preprocessing.
3. Data Exploration and Visualization:
Provide tools for exploring the data visually. Users should be able to generate various charts and graphs to gain insights from the data, such as historical trends, patterns, and correlations.
4. Predictive Modeling:
Develop predictive models to answer questions like the percent difference between historical usage rate assumptions and actual rates, resupply quantity calculations, and identify potential violations of minimum supply thresholds. Machine learning algorithms can be used for this purpose.


## 4. UML Use Case Diagram:
![Barrios UML Use Case Diagram drawio](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/82e9ab62-2b9e-4861-856c-5532ebbdb346)


## 5. UI Sketches:
![image](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/ac97de04-2627-4920-a378-a46cba1d2064)
![image](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/9319017e-a028-4f4b-8c5d-1fcfd657b5d5)
<img src="https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/77660057/873d8528-dac1-4d50-828f-351fd990c305" width="580" height="400">
![image](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/1c0b4357-8bcc-406e-87c7-594969158deb)


## 6. Key use-cases:
**Actors:**
* Client
* Data Analyst
* Predictive Modeling
* Database
* Email Provider

**Use Cases:**
1. **Evaluate Historical Consumable Usage**:
    - **Actor**: Data Analysts, Database
    - **Description**: Analyze data stored in the database to assess past consumption rates. This provides insights into how consumables have been used historically on the ISS, offering a foundation for predictive modeling and further analysis.
  
2. **Ensure Data is Readable**:
    - **Actor**: Data Analysts, System Admin
    - **Description**: Before any data analysis can occur, it's essential to ensure that the data is in a readable and usable format. This use case involves checking data for missing values, incorrect formats, or any other anomalies that might hinder analysis.
  
3. **Predict Future Consumable Needs**:
    - **Actor**: Data Analysts, Predictive Modeling
    - **Description**: Utilizing the historical data as a base, predictive models will be used to forecast future consumable needs. This involves identifying which consumables will be required in the coming years based on past trends and other parameters.
  
4. **Identify Potential Violations of Supply Thresholds**:
    - **Actor**: Predictive Modeling
    - **Description**: The predictive model will analyze the forecasted consumable needs against planned resupplies and identify any potential shortages. This use case pinpoints times when the ISS might not have enough of a particular consumable, based on projected usage and planned resupply missions.
  
5. **Store Information for Processing**:
    - **Actor**: Database
    - **Description**: The database system stores all the necessary data (both historical and forecasted) for analysis. This deals with the functions related to data storage, retrieval, and management to facilitate smooth analysis and reporting.
  
6. **Input ISS Data**:
    - **Actor**: System Admin
    - **Description**: The System Admin is responsible for importing new data into the system. This includes new ISS data or updated records that need to be analyzed. The input can be either manual or automated, depending on the infrastructure.


## 7. Architecture:
**Web Page**

Due to the security, users without login are prohibited to access data.
![EditSave_2023_09_25_11_03_02](https://github.com/Elizalizkika/ISS-Supply-Optimization-Project-/assets/144821207/224842b6-c8fc-446b-b607-6934276dce3b)

