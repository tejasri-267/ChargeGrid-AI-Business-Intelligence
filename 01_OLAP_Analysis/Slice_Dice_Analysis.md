# **OLAP Slice and Dice Analysis – ChargeGrid EV Dataset**

BUSINESS INTELLIGENCE ANALYSIS REPORT

## **1. Objective**

The objective is to perform OLAP Slice and Dice operations on the EV charging dataset to understand differences in customer charging behaviour and identify patterns across cities, time slots and weather conditions.

The analysis is divided into two operations:

- **SLICE:** Compare Subscriber and Pay-as-you-go customers separately.
- **DICE:** Analyze the combined dimensions of City, Time Slot and Weather.

The analysis uses all **1,800 charging session records** from the uploaded dataset.

# **PART A – OLAP SLICE ANALYSIS**

## **2. Subscriber vs Pay-as-you-go Analysis**

The dataset is divided into two user categories:

1. Subscriber
2. Pay-as-you-go

Each category is analyzed separately to understand its charging behaviour.

### **Table 1: Overall Charging Behaviour by User Type**

| Metric              | Subscriber | Pay-as-you-go |
| ------------------- | ---------- | ------------- |
| Total Sessions      | 1,186      | 614           |
| Session Share       | 65.89%     | 34.11%        |
| Avg. Energy (kWh)   | 16.77      | 19.57         |
| Avg. Duration (min) | 41.36      | 48.17         |
| Avg. Cost           | 185.15     | 216.56        |

### **Observations**

1. Subscribers account for the majority of charging sessions, contributing **65.89%** of all records.
2. Pay-as-you-go customers have a higher average charging duration of 48.17 minutes.
3. Pay-as-you-go customers consume an average of 19.57 kWh per session, compared with 16.77 kWh for subscribers.
4. The average cost per session is also higher for Pay-as-you-go customers.
5. Pay-as-you-go sessions last approximately 6.81 minutes longer on average.

**Interpretation:** Subscribers contribute more charging sessions overall, whereas Pay-as-you-go customers consume more energy and spend more time charging per session on average.

## **3. Time-Slot Analysis by User Type**

The charging sessions are grouped into Morning, Afternoon, Evening and Night to compare when each customer category uses charging stations.

### **Table 2: Charging Sessions by User Type and Time Slot**

| Time Slot | Subscriber | Pay-as-you-go |
| --------- | ---------- | ------------- |
| Morning   | 522        | 140           |
| Afternoon | 136        | 158           |
| Evening   | 461        | 206           |
| Night     | 67         | 110           |
| **Total** | **1,186**  | **614**       |

### **Visualization 1: User Type vs Time Slot**

Charging Sessions by User Type and Time Slot

Comparison of Subscriber and Pay-as-you-go session volumes.

![Charging Sessions by User Type and Time Slot](../Charging%20Sessions%20by%20User%20Type%20and%20Time%20Slot.png)

### **Observations**

- Subscribers show the highest charging activity during the morning, with 522 sessions.
- Pay-as-you-go customers show their highest activity during the evening, with 206 sessions.
- Afternoon charging sessions are higher among Pay-as-you-go customers.
- Night charging is also more common among Pay-as-you-go customers than subscribers.

### **Time-Slot Distribution Within Each Customer Category**

| Time Slot | Subscriber Share | Pay-as-you-go Share |
| --------- | ---------------- | ------------------- |
| Morning   | 44.01%           | 22.80%              |
| Afternoon | 11.47%           | 25.73%              |
| Evening   | 38.87%           | 33.55%              |
| Night     | 5.65%            | 17.92%              |

**Interpretation:** Subscribers primarily use charging stations during morning and evening periods. Pay-as-you-go customers show a more distributed charging pattern, with relatively greater activity during afternoon and night periods.

## **4. Average Charging Duration by User Type**

### **Table 3: Average Charging Duration**

| User Type     | Average Duration |
| ------------- | ---------------- |
| Subscriber    | 41.36 minutes    |
| Pay-as-you-go | 48.17 minutes    |

### **Visualization 2: Average Charging Duration by User Type**

Average Charging Duration by User Type

Comparison of mean charging time per session.

![Average Charging Duration by User Type](../Average%20Charging%20Duration%20by%20User%20Type.png)
**Interpretation:** Pay-as-you-go customers have approximately 16.47% higher average charging duration than subscribers. This is consistent with their higher average energy consumption per session.

# **PART B – OLAP DICE ANALYSIS**

## **5. City, Time Slot and Weather Analysis**

The DICE operation combines three dimensions to examine charging sessions at a more detailed level.

The dimensions are:

- **City:** Bengaluru, Chennai and Coimbatore.
- **Time Slot:** Morning, Afternoon, Evening and Night.
- **Weather:** Clear, Cloudy and Rain.

For every combination, the following measures are calculated:

1. Total charging sessions.
2. Average charging duration in minutes.

This creates 36 combinations (3 cities × 4 time slots × 3 weather conditions).

### **Table 4: DICE Analysis – Bengaluru**

| Time Slot | Weather | Sessions | Avg. Duration (min) |
| --------- | ------- | -------- | ------------------- |
| Morning   | Clear   | 161      | 40.95               |
| Morning   | Cloudy  | 50       | 38.14               |
| Morning   | Rain    | 36       | 37.75               |
| Afternoon | Clear   | 79       | 44.59               |
| Afternoon | Cloudy  | 32       | 43.24               |
| Afternoon | Rain    | 21       | 43.74               |
| Evening   | Clear   | 164      | 42.14               |
| Evening   | Cloudy  | 47       | 38.84               |
| Evening   | Rain    | 46       | 40.00               |
| Night     | Clear   | 47       | 41.22               |
| Night     | Cloudy  | 10       | 41.29               |
| Night     | Rain    | 11       | 40.37               |

**Observations:**

- Evening under Clear weather has the highest session count (164).
- Morning under Clear weather follows closely with 161 sessions.
- Night under Cloudy weather has only 10 sessions.
- Afternoon sessions have relatively higher average durations.

### **Table 5: DICE Analysis – Chennai**

| Time Slot | Weather | Sessions | Avg. Duration (min) |
| --------- | ------- | -------- | ------------------- |
| Morning   | Clear   | 147      | 42.00               |
| Morning   | Cloudy  | 50       | 43.72               |
| Morning   | Rain    | 54       | 34.92               |
| Afternoon | Clear   | 74       | 46.32               |
| Afternoon | Cloudy  | 20       | 39.65               |
| Afternoon | Rain    | 12       | 43.84               |
| Evening   | Clear   | 177      | 56.94               |
| Evening   | Cloudy  | 42       | 60.62               |
| Evening   | Rain    | 39       | 54.23               |
| Night     | Clear   | 42       | 43.37               |
| Night     | Cloudy  | 20       | 44.01               |
| Night     | Rain    | 8        | 45.81               |

**Observations:**

- Evening under Clear weather records the highest number of sessions (177).
- Evening under Cloudy weather has the highest average charging duration (60.62 minutes).
- All three evening weather categories show considerably longer charging durations.
- Morning under Rain has a comparatively low average duration of 34.92 minutes.

### **Table 6: DICE Analysis – Coimbatore**

| Time Slot | Weather | Sessions | Avg. Duration (min) |
| --------- | ------- | -------- | ------------------- |
| Morning   | Clear   | 103      | 41.70               |
| Morning   | Cloudy  | 32       | 36.66               |
| Morning   | Rain    | 29       | 38.47               |
| Afternoon | Clear   | 37       | 43.01               |
| Afternoon | Cloudy  | 11       | 45.34               |
| Afternoon | Rain    | 8        | 44.20               |
| Evening   | Clear   | 97       | 41.40               |
| Evening   | Cloudy  | 33       | 41.57               |
| Evening   | Rain    | 22       | 35.17               |
| Night     | Clear   | 29       | 40.77               |
| Night     | Cloudy  | 4        | 33.45               |
| Night     | Rain    | 6        | 45.15               |

**Observations:**

- Morning under Clear weather records the highest number of sessions (103).
- Evening under Clear weather follows with 97 sessions.
- Night under Cloudy weather has only four sessions.
- Evening under Rain has a relatively low average duration of 35.17 minutes.

## **6. Visualization – City, Time Slot and Weather**

The following chart compares session counts across all three cities and four time slots, separated by weather conditions.

### **Visualization 3: Combined City-Time-Weather Analysis**

Charging Sessions by City, Time Slot and Weather

Session counts for all 36 combinations of city, time slot and weather.

![Charging Sessions by City, Time Slot and Weather](../Charging%20Sessions%20by%20City,%20Time%20Slot%20and%20Weather.png)

## **7. Identification of Unusual Patterns**

The combined analysis reveals several interesting patterns.

### **1. Chennai has unusually long evening charging sessions**

The overall average charging duration for Chennai evening sessions is **57.13 minutes**.

This is significantly higher than:

| City       | Evening Average Duration |
| ---------- | ------------------------ |
| Chennai    | 57.13 min                |
| Bengaluru  | 41.15 min                |
| Coimbatore | 40.54 min                |

The Chennai evening pattern remains high under all three weather conditions:

- Clear: 56.94 minutes.
- Cloudy: 60.62 minutes.
- Rain: 54.23 minutes.

This suggests that the longer duration is not restricted to one particular weather category.

### **2. Clear weather dominates charging sessions**

Clear weather records the highest session count in all three cities.

Across the complete dataset:

| Weather | Total Sessions |
| ------- | -------------- |
| Clear   | 1,157          |
| Cloudy  | 351            |
| Rain    | 292            |

Clear weather accounts for approximately 64.28% of all sessions.

### **3. Morning and evening are major charging periods**

The overall time-slot distribution is:

| Time Slot | Total Sessions |
| --------- | -------------- |
| Morning   | 662            |
| Afternoon | 294            |
| Evening   | 667            |
| Night     | 177            |

Evening has the highest session count, closely followed by morning.

### **4. Low-frequency combinations exist**

The lowest session count occurs in Coimbatore during Night under Cloudy weather, with only four sessions.

Average duration for this combination is 33.45 minutes.

However, this is a very small sample, so the average should not be treated as a reliable general pattern.

## **8. Overall Comparison and Business Insights**

| Analysis Area            | Major Finding                                         |
| ------------------------ | ----------------------------------------------------- |
| Customer category        | Subscribers contribute 65.89% of sessions.            |
| Customer duration        | Pay-as-you-go customers have longer average sessions. |
| Subscriber preference    | Morning is the busiest period.                        |
| Pay-as-you-go preference | Evening is the busiest period.                        |
| Highest DICE combination | Chennai – Evening – Clear (177 sessions).             |
| Highest average duration | Chennai – Evening – Cloudy (60.62 min).               |
| Lowest DICE combination  | Coimbatore – Night – Cloudy (4 sessions).             |
| Dominant weather         | Clear weather.                                        |

**Business recommendations:**

- Charging operators can prioritize morning capacity for subscribers.
- Afternoon and night usage patterns among Pay-as-you-go customers should be considered when planning station availability.
- Chennai evening charging deserves further investigation because of its unusually high average duration.
- Coimbatore's low-frequency charging combinations can be monitored before making infrastructure decisions.
- Weather-based comparisons should be monitored over larger datasets to determine whether observed differences persist.

## **9. Conclusion**

The OLAP Slice and Dice operations provide a detailed understanding of customer charging behaviour and charging patterns across geographical and environmental dimensions.

The Slice analysis identifies differences between Subscriber and Pay-as-you-go customers. Subscribers contribute more total sessions, while Pay-as-you-go customers have higher average energy consumption, charging duration and cost.

The Dice analysis identifies Chennai evening sessions as an unusual pattern, with consistently higher average charging durations across all weather conditions. Clear weather also dominates charging activity across all three cities.

These findings help EV charging operators understand customer preferences, identify high-demand periods and improve charging station planning.

OLAP Slice and Dice Analysis Completed

*Methodology: Session counts and arithmetic mean charging durations were calculated directly from the uploaded CSV, grouped by the specified dimensions. Observed associations do not establish that weather or customer category causes differences in charging behaviour.*