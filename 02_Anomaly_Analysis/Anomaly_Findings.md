# **Operational Anomaly Detection – ChargeGrid EV Dataset**

SENIOR BUSINESS INTELLIGENCE ANALYSIS

## **1. Most Significant Operational Anomaly**

Operational anomaly identified

The most significant anomaly is **unusually long EV charging sessions during evening hours in Chennai**, compared with the corresponding evening sessions in Bengaluru and Coimbatore.

This pattern is particularly important because it occurs across all three weather conditions: Clear, Cloudy and Rain.

The analysis identifies Chennai evening charging as a potential operational bottleneck that deserves investigation before deciding whether additional DC Fast chargers are required.

## **2. Affected City and Time Period**

| Attribute                  | Finding                |
| -------------------------- | ---------------------- |
| Affected city              | Chennai                |
| Time period                | Evening                |
| Weather conditions         | Clear, Cloudy and Rain |
| Total evening sessions     | 258                    |
| Average charging duration  | 57.13 minutes          |
| Average energy consumption | 23.60 kWh              |

Chennai recorded 258 evening sessions, representing **37.66% of all 685 Chennai charging sessions**.

## **3. Supporting Numerical Evidence**

### **A. Comparison of evening charging across cities**

| City        | Evening Sessions | Avg. Duration | Avg. Energy   |
| ----------- | ---------------- | ------------- | ------------- |
| Bengaluru   | 257              | 41.15 min     | 16.57 kWh     |
| **Chennai** | **258**          | **57.13 min** | **23.60 kWh** |
| Coimbatore  | 152              | 40.54 min     | 16.15 kWh     |

Chennai's evening charging duration is approximately:

- 15.98 minutes higher than Bengaluru.
- 16.59 minutes higher than Coimbatore.
- 39.0% higher than the average of the other two cities.

Its average energy consumption is also substantially higher.

### **B. Comparison across Chennai time slots**

| Time Slot   | Sessions | Avg. Duration | Avg. Energy   |
| ----------- | -------- | ------------- | ------------- |
| Morning     | 251      | 40.82 min     | 16.51 kWh     |
| Afternoon   | 106      | 44.78 min     | 18.22 kWh     |
| **Evening** | **258**  | **57.13 min** | **23.60 kWh** |
| Night       | 70       | 43.83 min     | 17.40 kWh     |

The evening average duration is approximately 35.1% higher than the combined average for Chennai's other three time slots.

### **C. Weather-wise evidence**

| Weather | Chennai Evening Sessions | Avg. Duration | Avg. Energy |
| ------- | ------------------------ | ------------- | ----------- |
| Clear   | 177                      | 56.94 min     | 23.82 kWh   |
| Cloudy  | 42                       | 60.62 min     | 23.97 kWh   |
| Rain    | 39                       | 54.23 min     | 22.19 kWh   |

The pattern persists under every weather condition.

Cloudy weather has the highest average duration, at 60.62 minutes. However, Clear weather has the largest sample, with 177 sessions.

This suggests that the unusually long evening sessions cannot be explained by one particular weather category alone.

## **4. Supporting Visualization**

**Chart: Average Charging Duration by City and Time Slot**

Average Charging Duration – City vs Time Slot

Chennai's evening charging duration stands out against the corresponding time slots in the other cities. Values are in minutes.

![Average Charging Duration – City vs Time Slot](../02_Anomaly_Analysis/Average%20Charging%20Duration%20%E2%80%93%20City%20vs%20Time%20Slot.png)
**Chart interpretation:** Chennai shows a distinct increase in average charging duration during the evening. The other two cities remain around 41 minutes during the same period.

## **5. Why This Anomaly Matters to EV Charging Operations**

Longer charging sessions can affect the operational efficiency of charging stations.

The Chennai evening pattern raises three concerns:

**1. Longer charger occupancy**

A longer charging session means a charging connector may remain occupied for more time. This can reduce the number of vehicles that a charger can serve during a given operating period.

**2. Higher energy demand**

Chennai evening sessions consume an average of 23.60 kWh, compared with approximately 16.4 kWh in the other cities' evening sessions.

This indicates greater energy delivery per recorded session.

**3. Potential customer waiting time**

When charging demand and session duration are both high, station capacity may become a constraint. However, the dataset does not contain waiting-time or queue-length information, so actual customer delays cannot be established.

## **6. Possible Impact on the Decision to Add Fast Chargers**

The charger-type breakdown provides additional evidence.

### **Chennai evening: Charger-type comparison**

| Charger Type | Sessions | Average Duration | Average Energy |
| ------------ | -------- | ---------------- | -------------- |
| AC Slow      | 144      | 71.42 min        | 24.76 kWh      |
| DC Fast      | 114      | 39.08 min        | 22.13 kWh      |

Additional comparison:

| DC Fast Metric   | Evening   | Other Time Slots |
| ---------------- | --------- | ---------------- |
| Sessions         | 114       | 186              |
| Average Duration | 39.08 min | 23.70 min        |
| Average Energy   | 22.13 kWh | 13.44 kWh        |

The evening DC Fast sessions last approximately **64.9% longer** than Chennai's DC Fast sessions during other time slots. They also deliver approximately 64.6% more energy per session.

### **Operational interpretation**

The evidence provides a reason to investigate additional DC Fast charging capacity in Chennai.

DC Fast sessions already have a considerably shorter average duration than AC Slow sessions during the evening:

- AC Slow: 71.42 minutes.
- DC Fast: 39.08 minutes.

This indicates that DC Fast charging can provide shorter session durations for the observed evening charging activity.

However, the dataset does not establish that existing DC Fast chargers are insufficient.

Before investing in additional chargers, the operator should examine station-level DC Fast utilization, queue length, waiting time, charger availability and rejected charging requests.

**Possible decision:** Conduct a capacity assessment or a targeted DC Fast charger pilot at Chennai stations with the highest evening demand. Expand infrastructure only if utilization and waiting-time measurements confirm a capacity shortage.

## **7. Final BI Analyst Recommendation**

| Requirement                 | Finding                                                                         |
| --------------------------- | ------------------------------------------------------------------------------- |
| Identified anomaly          | Unusually long evening charging duration                                        |
| Affected city               | Chennai                                                                         |
| Occurrence                  | Evening, across all weather conditions                                          |
| Supporting sessions         | 258                                                                             |
| Average duration            | 57.13 minutes                                                                   |
| Average energy              | 23.60 kWh                                                                       |
| Fast charger relevance      | Evening DC Fast sessions average 39.08 minutes                                  |
| Possible operational impact | Longer connector occupancy and potential capacity constraints                   |
| Suggested action            | Investigate and pilot additional DC Fast capacity where utilization warrants it |

## **8. Conclusion**

The most significant operational anomaly in the ChargeGrid dataset is the unusually high average charging duration during evening hours in Chennai.

The anomaly is supported by 258 evening charging sessions with an average duration of 57.13 minutes and average energy consumption of 23.60 kWh. The pattern persists across Clear, Cloudy and Rain conditions.

The findings indicate an opportunity to investigate additional DC Fast charging capacity in Chennai. However, a final infrastructure investment decision requires additional operational information about charger utilization, waiting times and station capacity.

**Final recommendation:** Prioritize Chennai's evening charging operations for further investigation before making additional DC Fast charger investments.

*Data integrity note: This is a descriptive anomaly identified through grouped averages and comparisons, not a statistically validated outlier or proof of charging congestion. All reported figures above are calculated from the uploaded CSV.*