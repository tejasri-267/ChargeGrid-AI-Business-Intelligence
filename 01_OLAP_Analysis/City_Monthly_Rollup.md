# **OLAP Roll-Up Analysis – ChargeGrid EV Charging Dataset**

BUSINESS INTELLIGENCE ANALYSIS

## **1. Objective**

The objective is to perform an **OLAP Roll-Up operation** on the EV charging session dataset by aggregating individual charging session records into higher-level summaries.

The analysis covers two dimensions:

- **City-wise analysis:** Aggregate charging sessions by city.
- **Month-wise analysis:** Aggregate charging sessions by calendar month.

The two measures used are:

1. Total charging sessions.
2. Average charging duration in minutes.

## **2. City-Wise OLAP Roll-Up Analysis**

The individual charging session records are grouped by city to calculate the total number of sessions and average charging duration.

**Table 1: Total Charging Sessions by City**

| City            | Total Sessions |
| --------------- | -------------- |
| Bengaluru       | 704            |
| Chennai         | 685            |
| Coimbatore      | 411            |
| **Grand Total** | **1,800**      |

**Table 2: Average Charging Duration by City**

| City       | Average Duration (Minutes) |
| ---------- | -------------------------- |
| Bengaluru  | 41.27                      |
| Chennai    | 47.88                      |
| Coimbatore | 40.82                      |

### **Visualization 1: Total Charging Sessions by City**

Total Charging Sessions by City

Comparison of charging session volumes across three cities.

![Total Charging Sessions by City](../Total%20Charging%20Sessions%20by%20City.png)

### **Visualization 2: Average Charging Duration by City**

Average Charging Duration by City

Average session duration measured in minutes.

![Average Charging Duration by City](../Average%20Charging%20Duration%20by%20City.png)
### **City-Wise Observations**

1. Bengaluru records the highest number of charging sessions with **704 sessions**.
2. Chennai follows closely with **685 sessions**.
3. Coimbatore has the lowest charging activity, with **411 sessions**.
4. Chennai has the highest average charging duration of **47.88 minutes**.
5. Coimbatore has the lowest average charging duration of **40.82 minutes**.

**Interpretation:** Bengaluru has the highest charging session volume, while Chennai has longer average charging sessions. This indicates differences in charging activity and session duration across cities.

## **3. Month-Wise OLAP Roll-Up Analysis**

The individual session records are grouped by calendar month to calculate the total number of charging sessions and average charging duration.

**Table 3: Total Charging Sessions by Month**

| Month           | Total Sessions |
| --------------- | -------------- |
| May 2026        | 621            |
| June 2026       | 614            |
| July 2026       | 565            |
| **Grand Total** | **1,800**      |

**Table 4: Average Charging Duration by Month**

| Month     | Average Duration (Minutes) |
| --------- | -------------------------- |
| May 2026  | 43.58                      |
| June 2026 | 43.39                      |
| July 2026 | 44.12                      |

### **Visualization 3: Total Charging Sessions by Month**

Total Charging Sessions by Month

Monthly comparison of EV charging session volume.

![Total Charging Sessions by Month](../Total%20Charging%20Sessions%20by%20Month.png)
### **Visualization 4: Average Charging Duration by Month**

Average Charging Duration by Month

Monthly average charging duration in minutes.

![Average Charging Duration by Month](../Average%20Charging%20Duration%20by%20Month.png)
### **Month-Wise Observations**

1. May records the highest number of charging sessions with **621 sessions**.
2. June records 614 sessions, showing a slight decrease compared with May.
3. July records the lowest total with 565 sessions.
4. July has the highest average charging duration of **44.12 minutes**.
5. June has the lowest average charging duration of **43.39 minutes**.

**Interpretation:** Charging session volume decreases across the reported monthly totals, while average charging duration remains relatively stable. July records the highest average charging duration despite having fewer sessions.

**Data coverage note:** The dataset covers all 31 days of May, all 30 days of June, but only 29 days of July (up to July 29). Therefore, July's lower total should not be interpreted as a full-month decline.

For additional context:

| Month | Sessions | Days Covered | Sessions per Day |
| ----- | -------- | ------------ | ---------------- |
| May   | 621      | 31           | 20.03            |
| June  | 614      | 30           | 20.47            |
| July  | 565      | 29           | 19.48            |

June actually has the highest average number of sessions per observed day.

## **4. Comparison of Major Findings**

| Analysis                  | Highest             | Lowest                 |
| ------------------------- | ------------------- | ---------------------- |
| Sessions by city          | Bengaluru (704)     | Coimbatore (411)       |
| Average duration by city  | Chennai (47.88 min) | Coimbatore (40.82 min) |
| Sessions by month         | May (621)           | July (565)             |
| Average duration by month | July (44.12 min)    | June (43.39 min)       |

## **5. Overall Business Insights**

The OLAP roll-up analysis reveals the following business insights:

- **City performance:** Bengaluru generates the highest charging session volume, making it the leading city in terms of recorded charging activity.
- **Charging duration:** Chennai has longer average charging sessions than Bengaluru and Coimbatore.
- **Monthly performance:** May has the highest total session count, but June has the highest daily average session count.
- **Duration trends:** Average charging duration remains consistent across the three months, with only minor fluctuations.
- **Business opportunity:** Coimbatore has comparatively lower session volume and may require further investigation into station utilization and customer demand.

## **6. Conclusion**

The OLAP roll-up operation successfully aggregates the 1,800 EV charging session records into city-wise and month-wise summaries.

The analysis identifies Bengaluru as the leading city in charging session volume, while Chennai has the highest average charging duration. At the monthly level, May records the highest total charging sessions, whereas July records the highest average charging duration.

These aggregated results help identify differences in charging behaviour, compare geographical performance, and understand monthly trends. They can support business decisions related to charging station utilization, infrastructure planning and operational improvements.

