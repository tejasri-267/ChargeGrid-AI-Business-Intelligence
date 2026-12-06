
# ChargeGrid — AI-Assisted Business Intelligence

An AI-assisted Business Intelligence project focused on analyzing EV charging operations and developing data-driven recommendations for fast-charger expansion.

## Project Overview

ChargeGrid operates electric vehicle (EV) charging stations across Coimbatore, Chennai, and Bengaluru. The project addresses a key operational question:

**Where should ChargeGrid add fast chargers next quarter, and why?**

Using AI-assisted data analysis and OLAP techniques, the project explores charging-session patterns, identifies operational anomalies, and translates analytical findings into business recommendations.

## Business Objectives

- Analyze charging-session performance across three cities.
- Examine monthly, weekly, and time-slot usage patterns.
- Understand differences between subscriber and pay-as-you-go users.
- Identify operational anomalies that may affect charging infrastructure.
- Develop evidence-based recommendations for fast-charger expansion.
- Design an executive dashboard to support management decisions.

## Dataset Description

The project uses `chargegrid_sessions.csv`, containing 1,800 EV charging sessions recorded over a 90-day period.

**Geographical coverage:**
- Coimbatore
- Chennai
- Bengaluru

**Key attributes:**
- Session and station information
- Date and time-slot details
- City and charger type
- User type and connector type
- Energy consumption
- Charging duration and cost
- Day of week and weather conditions

## Methodology

### 1. AI-Assisted OLAP Analysis

Applied OLAP-style analytical operations using ChatGPT Advanced Data Analysis:

- **Roll-up:** Aggregated charging sessions and average duration by city and month.
- **Drill-down:** Examined weekly and time-slot patterns for an individual city.
- **Slice:** Analyzed charging behaviour by user type.
- **Dice:** Explored charging patterns across city, time slot, and weather conditions.

### 2. Anomaly Identification

Analyzed the session data to identify an operational anomaly with potential business significance. Supporting visualizations were used to examine the finding.

### 3. Business Decision Analysis

Classified the fast-charger expansion decision as structured, semi-structured, or unstructured, with justification.

Developed three candidate recommendations, evaluated their advantages and disadvantages, and selected an action supported by the analytical findings.

### 4. Executive Dashboard

Created an executive dashboard mockup highlighting 3–4 key performance indicators (KPIs) relevant to EV charging operations and infrastructure planning.

## Tools & Technologies

- **ChatGPT Advanced Data Analysis** — Data exploration and OLAP-style analysis
- **ChatGPT** — Business decision framing and recommendations
- **OpenAI Image Generation** — Executive dashboard mockup
- **Markdown** — Project documentation
- **Git & GitHub** — Version control and project hosting

## Project Structure

```text
ChargeGrid-AI-Business-Intelligence/
│
├── 01_OLAP_Analysis
│   ├── Dataset_Overview.md
│   ├── City_Monthly_Rollup.md
│   ├── Weekly_TimeSlot_Drilldown.md
│   └── Slice_Dice_Analysis.md
│
├── 02_Anomaly_Analysis
│   ├── Anomaly_Findings.md
│   └── Anomaly_Chart.png
│
├── 03_Business_Recommendations
│   ├── Decision_Classification.md
│   └── Business_Recommendations.md
│
├── 04_Dashboard
│   ├── Dashboard_Overview.md
│   └── ChargeGrid_Dashboard_Mockup.png
│
├── 05_Executive_Report
│   │
└── ChargeGrid_Executive_Brief.pdf
│  
│
└── README.md
```

## Key Deliverables

1. OLAP analysis and supporting findings.
2. Operational anomaly identification with visualization.
3. Business decision classification and recommendations.
4. Executive dashboard mockup with KPI captions.
5. One-page executive brief.
6. Appendix containing the actual prompts used.
7. Critical reflection on AI-generated insights and human verification.

## Project Outcome

The project demonstrates how AI-assisted Business Intelligence can support operational analysis, uncover usage patterns, and translate data insights into actionable infrastructure planning recommendations.

*All recommendations and conclusions should be validated against the underlying dataset before being treated as business decisions.*
