# **OLAP Drill-Down Analysis – Bengaluru EV Charging Sessions**

Analysis completed

ChargeGrid Dataset · May–July 2026

## **1. Objective**

The objective is to perform an **OLAP Drill-Down operation** on the EV charging dataset by selecting Bengaluru and examining its charging activities at a more detailed level.

The analysis covers:

1. Weekly charging sessions.
2. Weekly average charging duration.
3. Time-slot-wise charging sessions.
4. Identification of busiest time slots.
5. Weekday versus weekend charging patterns.

**Selected city:** Bengaluru

# **704**

Total sessions

# **41.27**

Average duration (min)

## **2. Weekly Charging Session Analysis**

The Bengaluru charging records are grouped into calendar weeks, starting Monday and ending Sunday.

**Table 1: Total Charging Sessions and Average Duration by Week**

| Week           | Total Sessions | Avg. Duration (min) |
| -------------- | -------------- | ------------------- |
| May 1–3        | 24             | 39.61               |
| May 4–10       | 61             | 42.03               |
| May 11–17      | 57             | 42.69               |
| May 18–24      | 51             | 43.83               |
| May 25–31      | 42             | 36.26               |
| June 1–7       | 47             | 37.11               |
| June 8–14      | 49             | 38.71               |
| June 15–21     | 68             | 43.34               |
| June 22–28     | 71             | 40.46               |
| June 29–July 5 | 56             | 44.33               |
| July 6–12      | 55             | 43.75               |
| July 13–19     | 50             | 45.55               |
| July 20–26     | 54             | 37.39               |
| July 27–29     | 19             | 36.97               |
| **Total**      | **704**        | **41.27 overall**   |

*Note: The first and last weeks are partial weeks because the dataset starts on May 1 and ends on July 29.*

### **Visualization 1: Weekly Charging Sessions**

Weekly Charging Sessions – Bengaluru

Number of charging sessions recorded in each calendar week.

![Weekly Charging Sessions – Bengaluru](../Weekly%20Charging%20Sessions%20%E2%80%93%20Bengaluru.png)
### **Visualization 2: Weekly Average Charging Duration**

Weekly Average Charging Duration – Bengaluru

Average charging duration in minutes for each calendar week.

![Weekly Average Charging Duration – Bengaluru](../Weekly%20Average%20Charging%20Duration%20%E2%80%93%20Bengaluru.png)
### **Weekly Observations**

1. The highest number of charging sessions occurred during **June 22–28, with 71 sessions**.
2. The lowest count among complete weeks occurred during May 25–31, with 42 sessions.
3. The highest weekly average charging duration was recorded during July 13–19, at **45.55 minutes**.
4. The lowest weekly average duration was recorded during May 25–31, at **36.26 minutes**.
5. Charging activity fluctuates across weeks rather than following a continuous increasing or decreasing pattern.

**Interpretation:** Bengaluru experienced its strongest weekly charging activity in the last week of June. However, the longest average charging duration occurred in mid-July, indicating that higher session volume does not necessarily mean longer charging sessions.

## **3. Charging Sessions by Time Slot**

The charging sessions are grouped into four time slots: Morning, Afternoon, Evening and Night.

**Table 2: Time-Slot-Wise Charging Analysis**

| Time Slot | Total Sessions | Average Duration (min) | Share    |
| --------- | -------------- | ---------------------- | -------- |
| Morning   | 247            | 39.92                  | 35.09%   |
| Afternoon | 132            | 44.13                  | 18.75%   |
| Evening   | 257            | 41.15                  | 36.51%   |
| Night     | 68             | 41.09                  | 9.66%    |
| **Total** | **704**        | **41.27 overall**      | **100%** |

### **Visualization 3: Charging Sessions by Time Slot**

Charging Sessions by Time Slot – Bengaluru

Distribution of 704 charging sessions across four time slots.

![Charging Sessions by Time Slot – Bengaluru](../Charging%20Sessions%20by%20Time%20Slot%20%E2%80%93%20Bengaluru.png)

### **Busiest Time Slots**

**1. Evening**

Busiest

# **257 sessions**

36.51% of all Bengaluru sessions

**2. Morning**

# **247 sessions**

35.09% of all Bengaluru sessions

### **Time-Slot Observations**

1. Evening is the busiest time slot, with 257 charging sessions.
2. Morning follows closely with 247 sessions.
3. Afternoon records 132 sessions.
4. Night has the lowest charging activity, with only 68 sessions.
5. Afternoon has the highest average charging duration at 44.13 minutes.

**Interpretation:** Charging demand is concentrated during morning and evening hours. Evening is the busiest period, while afternoon sessions have a higher average duration.

## **4. Weekday and Weekend Charging Pattern**

For this analysis:

- **Weekdays:** Monday to Friday.
- **Weekends:** Saturday and Sunday.

The classification is based on the actual calendar dates in the dataset.

**Table 3: Weekday vs Weekend Analysis**

| Metric                 | Weekday | Weekend |
| ---------------------- | ------- | ------- |
| Total Sessions         | 454     | 250     |
| Share of Sessions      | 64.49%  | 35.51%  |
| Observed Days          | 64      | 26      |
| Sessions per Day       | 7.09    | 9.62    |
| Average Duration (min) | 39.77   | 44.00   |

### **Visualization 4: Weekday vs Weekend Sessions per Day**

Average Daily Charging Sessions – Bengaluru

Normalizes weekday and weekend activity by the number of observed days.

![Average Daily Charging Sessions – Bengaluru](../Average%20Daily%20Charging%20Sessions%20%E2%80%93%20Bengaluru.png)
### **Table 4: Time-Slot Distribution by Weekday and Weekend**

| Time Slot | Weekday Sessions | Weekend Sessions |
| --------- | ---------------- | ---------------- |
| Morning   | 210              | 37               |
| Afternoon | 40               | 92               |
| Evening   | 170              | 87               |
| Night     | 34               | 34               |
| **Total** | **454**          | **250**          |

### **Visualization 5: Weekday vs Weekend Time-Slot Distribution**

Time-Slot Distribution: Weekday vs Weekend

Percentage of each day type's sessions occurring in each time slot.

![Time-Slot Distribution - Weekday vs Weekend](../Time-Slot%20Distribution-%20Weekday%20vs%20Weekend.png)### **Weekday and Weekend Observations**

1. Weekdays account for 454 sessions, compared with 250 weekend sessions.
2. However, weekdays cover 64 days, whereas weekends cover only 26 days.
3. On a daily basis, weekends record **9.62 sessions per day**, compared with 7.09 on weekdays.
4. Weekend charging activity per day is approximately 35.5% higher.
5. Weekday charging is concentrated in the morning, with 210 sessions.
6. Weekend charging is concentrated in the afternoon, with 92 sessions.
7. Average weekend charging duration is 44.00 minutes, compared with 39.77 minutes on weekdays.

**Interpretation:** Although weekdays have more sessions in total, weekends have higher charging activity per observed day. Weekday sessions are concentrated in the morning and evening, while weekend sessions are more evenly distributed between afternoon and evening.

## **5. Overall Business Insights**

The drill-down analysis of Bengaluru reveals the following findings:

| Area                | Important Finding                                        |
| ------------------- | -------------------------------------------------------- |
| Weekly performance  | June 22–28 has the highest weekly volume (71 sessions).  |
| Weekly duration     | July 13–19 has the highest average duration (45.55 min). |
| Busiest time slot   | Evening (257 sessions).                                  |
| Second busiest slot | Morning (247 sessions).                                  |
| Lowest activity     | Night (68 sessions).                                     |
| Weekday pattern     | Morning has the highest number of sessions.              |
| Weekend pattern     | Afternoon has the highest number of sessions.            |
| Daily demand        | Weekends average 9.62 sessions per day.                  |

## **6. Conclusion**

The OLAP drill-down analysis provides a detailed understanding of EV charging behaviour in Bengaluru.

The analysis identifies evening as the busiest charging period and June 22–28 as the week with the highest session volume. Weekend charging activity is higher on a per-day basis than weekday activity, while weekday charging is primarily concentrated in the morning.

These findings can help EV charging operators identify peak-demand periods, plan charging station capacity, optimize resource allocation and improve customer service.

OLAP Drill-Down Analysis Completed