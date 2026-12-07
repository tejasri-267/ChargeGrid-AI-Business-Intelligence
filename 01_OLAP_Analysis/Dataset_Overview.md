# **EV Charging Session Dataset – Exploratory Data Analysis (EDA)**

BUSINESS INTELLIGENCE DATA PROFILING REPORT

## **1. Dataset Overview**

The uploaded EV charging session dataset contains records of electric vehicle charging activities across multiple cities.

| Attribute         | Finding                         |
| ----------------- | ------------------------------- |
| Dataset name      | ChargeGrid EV Charging Sessions |
| Total records     | **1,800**                       |
| Total columns     | **13**                          |
| Cities covered    | 3                               |
| Charging stations | 24                              |
| Date range        | 1 May 2026 – 29 July 2026       |
| Duration of data  | 90 days                         |
| Missing values    | 0                               |
| Duplicate records | 0                               |

## **2. Column Names and Data Types**

The dataset contains 13 columns with the following data types.

| No. | Column Name    | Data Type | Description                          |
| --- | -------------- | --------- | ------------------------------------ |
| 1   | session_id     | Integer   | Unique charging session identifier   |
| 2   | date           | Date      | Date of the charging session         |
| 3   | city           | Text      | City where charging occurred         |
| 4   | station_id     | Text      | Charging station identifier          |
| 5   | charger_type   | Text      | AC Slow or DC Fast                   |
| 6   | connector_type | Text      | Connector used for charging          |
| 7   | user_type      | Text      | Subscriber or Pay-as-you-go          |
| 8   | energy_kwh     | Decimal   | Energy consumed in kWh               |
| 9   | duration_min   | Decimal   | Charging duration in minutes         |
| 10  | cost           | Decimal   | Cost of the charging session         |
| 11  | day_of_week    | Text      | Day on which charging occurred       |
| 12  | time_slot      | Text      | Morning, Afternoon, Evening or Night |
| 13  | weather        | Text      | Weather conditions during charging   |

**Note:** The `date` column is stored as an object/string in the original CSV. It should be converted to the Date data type when importing into Power BI.

## **3. Date Range and Cities Covered**

### **Date Range**

START DATE

**01 May 2026**

END DATE

**29 July 2026**

The dataset covers 90 consecutive calendar days.

### **Cities Covered**

The dataset includes EV charging sessions from three cities:

| City       | Number of Sessions |
| ---------- | ------------------ |
| Bengaluru  | 704                |
| Chennai    | 685                |
| Coimbatore | 411                |
| **Total**  | **1,800**          |

Distribution of charging sessions across the three cities.

![alt text](../chart-bar.png)

## **4. Total Number of Records**

The dataset contains:

# **1,800**

**Total charging session records**

13 columns across 1,800 rows.

Each record represents an individual EV charging session.

The `session_id` column contains 1,800 unique identifiers, ranging from 1 to 1800.

## **5. Missing Value Analysis**

Missing values were checked across all 13 columns.

| Column         | Missing Values |
| -------------- | -------------- |
| session_id     | 0              |
| date           | 0              |
| city           | 0              |
| station_id     | 0              |
| charger_type   | 0              |
| connector_type | 0              |
| user_type      | 0              |
| energy_kwh     | 0              |
| duration_min   | 0              |
| cost           | 0              |
| day_of_week    | 0              |
| time_slot      | 0              |
| weather        | 0              |
| **Total**      | **0**          |

No missing values detected

**Observation:** All 13 columns are complete. No missing-value treatment is required before beginning the analysis.

## **6. Duplicate Record Analysis**

The dataset was checked for completely duplicated rows.

| Check             | Result |
| ----------------- | ------ |
| Total records     | 1,800  |
| Duplicate records | 0      |
| Unique records    | 1,800  |

No duplicate records detected

**Observation:** All 1,800 records are unique. No duplicate-row removal is required.

## **7. Brief Business Overview**

The dataset provides information about EV charging behaviour, energy consumption, charging costs, and station usage.

### **Key observations**

| Business Attribute | Dataset Information                   |
| ------------------ | ------------------------------------- |
| Charging types     | AC Slow and DC Fast                   |
| Connector types    | CCS2, CHAdeMO and Type 2              |
| User categories    | Subscriber and Pay-as-you-go          |
| Time slots         | Morning, Afternoon, Evening and Night |
| Weather conditions | Clear, Cloudy and Rain                |
| Charging stations  | 24                                    |

### **Basic numerical overview**

| Metric                   | Average | Minimum | Maximum |
| ------------------------ | ------- | ------- | ------- |
| Energy consumption (kWh) | 17.72   | 3.63    | 43.52   |
| Charging duration (min)  | 43.68   | 8.00    | 103.40  |
| Charging cost            | 195.87  | 34.65   | 490.21  |

Additional dataset totals:

- Total energy consumed: **31,903.01 kWh**
- Total charging cost: **352,563.00**

## **8. Final Conclusion**

The ChargeGrid EV Charging Session dataset contains 1,800 unique charging records collected across Bengaluru, Chennai and Coimbatore over a 90-day period.

The dataset contains 13 columns covering session details, charging infrastructure, customer categories, energy consumption, charging duration, costs, time slots and weather conditions.

The initial data-quality assessment identifies:

- No missing values.
- No duplicate records.
- No date parsing failures.
- 1,800 unique session IDs.
- Consistent coverage across 90 calendar days.

**BI Analyst's Assessment:** The dataset is suitable for proceeding with data cleaning verification, exploratory data analysis and Power BI dashboard development. The available attributes can support further analysis of city-wise charging demand, energy consumption, revenue, charging patterns, customer behaviour and charger utilization.