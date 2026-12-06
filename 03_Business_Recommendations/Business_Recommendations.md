# **Candidate Recommendations for ChargeGrid – Operational Anomaly Analysis**

BUSINESS INTELLIGENCE & DECISION SUPPORT

## **1. Identified Operational Anomaly**

The previous OLAP analysis identified **unusually long charging durations during evening hours in Chennai**.

The following numerical evidence supports this finding:

| Metric                                           | Finding       |
| ------------------------------------------------ | ------------- |
| City                                             | Chennai       |
| Evening charging sessions                        | 258           |
| Share of Chennai sessions                        | 37.66%        |
| Average charging duration                        | 57.13 minutes |
| Average energy consumption                       | 23.60 kWh     |
| Average duration during other Chennai time slots | 42.30 minutes |

Additional evidence:

- Chennai evening charging duration is approximately 39.6% higher than the combined average for Bengaluru and Coimbatore evening sessions.
- AC Slow evening sessions in Chennai average 71.42 minutes.
- DC Fast evening sessions average 39.08 minutes.

Based on this anomaly, three candidate recommendations can be considered.

## **2. Comparison of Three Candidate Recommendations**

| Criteria                   | Recommendation 1: Add DC Fast Chargers                                                                                                | Recommendation 2: Encourage Off-Peak Charging                                                                                                  | Recommendation 3: Conduct Targeted Capacity Assessment                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Proposed action**        | Introduce additional DC Fast chargers at selected Chennai stations, prioritizing evening demand.                                      | Introduce limited off-peak charging incentives to encourage customers to charge outside evening hours.                                         | Examine evening charger utilization and waiting patterns at Chennai stations before committing to expansion.                                     |
| **Supporting evidence**    | 258 evening sessions; average duration 57.13 minutes. DC Fast sessions average 39.08 minutes compared with 71.42 minutes for AC Slow. | Evening accounts for 258 sessions (37.66%). Its average duration is 57.13 minutes compared with 42.30 minutes during other Chennai time slots. | Station CHE-03 records 37 evening sessions, while CHE-04 records the highest station-level average duration of 62.69 minutes across 29 sessions. |
| **Advantages**             | Can potentially reduce charging time and improve service capacity during evening periods.                                             | May distribute charging demand across different time periods and reduce evening concentration without immediately adding equipment.            | Helps identify the stations that genuinely require additional fast chargers and reduces the risk of unnecessary investment.                      |
| **Disadvantages**          | Requires additional capital investment, equipment, installation and electricity infrastructure.                                       | Customers may not respond to incentives. Discounts may also reduce revenue.                                                                    | Requires additional monitoring and delays the final investment decision.                                                                         |
| **Operational trade-offs** | Higher infrastructure cost in exchange for potentially improved evening charging capacity.                                            | Lower infrastructure expenditure in exchange for possible reductions in charging revenue and uncertain customer participation.                 | Greater decision accuracy in exchange for additional assessment time and operational effort.                                                     |

## **3. Detailed Explanation of Recommendations**

### **Recommendation 1: Add DC Fast Chargers in Chennai**

**Proposed action:** Increase DC Fast charging capacity at selected Chennai stations, initially through a limited pilot.

Supporting evidence:

| Charger Type | Evening Sessions | Average Duration |
| ------------ | ---------------- | ---------------- |
| AC Slow      | 144              | 71.42 min        |
| DC Fast      | 114              | 39.08 min        |

Station-level observations also provide useful location indicators:

| Station | Evening Sessions | Average Duration |
| ------- | ---------------- | ---------------- |
| CHE-03  | 37               | 59.48 min        |
| CHE-04  | 29               | 62.69 min        |

CHE-03 has the highest evening session count, while CHE-04 has the highest average duration.

**Advantage:** Additional DC Fast capacity could help serve customers requiring longer charging sessions more efficiently.

**Disadvantage:** Installation requires investment, and the existing data does not prove that current DC Fast infrastructure is insufficient.

**Trade-off:** ChargeGrid must balance infrastructure investment against the potential improvement in evening charging operations.

### **Recommendation 2: Encourage Off-Peak Charging**

**Proposed action:** Introduce limited incentives to encourage customers to use charging stations during morning, afternoon or night periods instead of concentrating their charging activity in the evening.

Supporting evidence:

| Chennai Time Slot | Sessions | Average Duration |
| ----------------- | -------- | ---------------- |
| Morning           | 251      | 40.82 min        |
| Afternoon         | 106      | 44.78 min        |
| Evening           | 258      | 57.13 min        |
| Night             | 70       | 43.83 min        |

**Advantage:** This approach may distribute charging demand across different time slots without immediately requiring new charging infrastructure.

**Disadvantage:** Customer response to incentives is uncertain, and offering discounts could reduce revenue.

**Trade-off:** ChargeGrid may sacrifice some charging revenue per session in exchange for potentially reducing evening demand.

### **Recommendation 3: Conduct a Targeted Capacity Assessment**

**Proposed action:** Perform a focused operational assessment of Chennai charging stations, particularly CHE-03 and CHE-04, before making a permanent infrastructure investment.

The assessment should examine actual charger utilization, waiting time, queue length and charger availability during evening hours.

Supporting evidence:

- CHE-03 records 37 evening sessions.
- CHE-04 records an average charging duration of 62.69 minutes across 29 evening sessions.
- Chennai's overall evening average duration is 57.13 minutes.
- The dataset does not contain actual waiting-time or queue-length measurements.

**Advantage:** Helps management distinguish between longer individual charging sessions and an actual shortage of charging infrastructure.

**Disadvantage:** Requires additional monitoring and postpones the final installation decision.

**Trade-off:** ChargeGrid spends additional time collecting operational evidence to reduce the risk of investing in unsuitable locations.

## **4. Final Comparison and Most Suitable Recommendation**

**Recommended approach: Recommendation 1 with a targeted, evidence-based pilot.**

Considering the identified anomaly, the most suitable infrastructure response is to **pilot additional DC Fast charging capacity at selected Chennai stations**, rather than immediately expanding across the entire city.

The reasons are:

1. Chennai has 258 evening charging sessions, representing 37.66% of its recorded charging activity.
2. Its average evening charging duration is 57.13 minutes, considerably higher than other time slots and the other two cities.
3. DC Fast sessions average 39.08 minutes, compared with 71.42 minutes for AC Slow sessions.
4. CHE-03 has the highest observed evening session count, making it a candidate for further site assessment.
5. CHE-04 has the highest average station-level evening duration, making it another candidate for investigation.

**Important condition:** The pilot should be preceded by a targeted capacity assessment to verify actual charger utilization and customer waiting times. The dataset identifies a charging-duration anomaly, but does not independently establish a capacity shortage.

## **5. Conclusion**

The three recommendations provide different approaches to addressing Chennai's unusually long evening charging sessions.

Adding DC Fast chargers offers a direct infrastructure response, off-peak incentives attempt to distribute charging demand, and a capacity assessment helps validate whether additional infrastructure is necessary.

**Final decision:** ChargeGrid should prioritize a targeted DC Fast charger pilot in Chennai, using CHE-03 and CHE-04 as initial candidate stations for assessment. This approach directly addresses the identified anomaly while avoiding an unsupported citywide infrastructure expansion.