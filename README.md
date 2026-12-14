# 🌍 Breathing India: Air Quality Index of India (2015-2020)

A Power BI dashboard analyzing Air Quality Index (AQI) across Indian cities from 2015 to 2020. Visualizes pollution trends, most polluted / cleanest cities, seasonal patterns, and the road to clean air.

## Dashboard Preview

![Page 1 - Air Quality Index Of Cities](Dashboard_page1.png)

![Page 2 - Breathing India](Dashboard_page2.png)

## 📊 Dashboard Overview

- **Total Records:** 29,531 days
- **Period:** 2015 - 2020
- **Cities Covered:** 26 cities including Ahmedabad, Delhi, Patna, Gurugram, Lucknow, Kolkata, Mumbai, Bengaluru, Chennai, Kochi, Thiruvananthapuram, Aizawl, Shillong
- **Tool:** Power BI Desktop

### 📄 Pages
1.  **Air Quality Index Of Cities** - City-wise AQI, AQI Bucket distribution, Quarterly trend, PM2.5 & Unsafe Days %
2.  **Breathing India: Insights And The Road To Clean Air** - 7 Key Insights + Solutions

## 🔑 Key Insights

**1. Ahmedabad is The Most Polluted City**
Highest average AQI of *452.1 - Severe*. Out of 1,334 days with AQI data (total 2,009 rows), 638 days (47.8%) were Severe in Raw Data. This is almost double of Delhi.

**2. North India is More Polluted Than South India**
Top 5 polluted: Ahmedabad (452.1), Delhi (259.5), Patna (240.8), Gurugram (225.1), Lucknow (218.0) - all North / West India.
Cleaner South: Thiruvananthapuram (75.9), Coimbatore (73.0), Bengaluru (94.3).

**3. Cleanest City is Aizawl**
Lowest average AQI of **34.8 - Good**. 75% of days are Good(85 out of 113 days). Shillong (53.8) is 2nd cleanest. Reason: Less industries, more trees, less vehicles.

**4. Winter is The Most Dangerous Season**
Worst month: **November (Avg AQI 235)**, followed by January (225.5) & December (222). Best month: **July (124.4)** - Monsoon washes pollution. Reason: Cold air traps pollution + Diwali crackers + stubble burning.

**5. Only 4.5% of Days Are Good**
Out of 29,531 days:
- Good: 4.55% (1,343 days)
- Satisfactory: 29.3% (8,654 days)
- Moderate: 39.46% (11,652 days)
- Poor: 11.96% (3,532 days)
- Very Poor: 7.91% (2,337 days)
- Severe: 6.82% (2,013 days)
- **Poor + Very Poor + Severe = 26.7%** - 1 in 4 days is dangerous to breathe.

**6. Air Quality Improved in 2020**
Average AQI in 2016 was **205.1**, in 2020 (Jan-July) dropped to **114**. Reason: COVID lockdown stopped vehicles & factories. Proves controlling pollution can clean the air.

**7. Main Pollutants Are PM2.5 & CO**
AQI has strongest correlation with **CO (0.70)** and **PM2.5 (0.61)**. Average PM2.5: **66.23 µg/m³**. Percentage of Unsafe Days: **66.15%**. Main sources: Vehicle smoke, factory smoke, dust.

## 💡 Solutions - How Can We Improve?

**For Ahmedabad & Delhi:**
- Strict pollution filters in factories, control chemical waste
- Control construction dust - water spraying, covering
- In winter (Nov-Jan), reduce old vehicles, apply odd-even rule

**For Government:**
- Increase public transport, Metro, EV buses
- Increase green cover - Plant 1 lakh trees
- Give machines / subsidy to farmers instead of stubble burning
- Install real-time AQI display boards

**For People:**
- On AQI 200+ days, use N95 mask, avoid morning walks
- For short distance, use cycle, do car pooling
- Do not burn waste, reduce crackers

**For Industries:**
- Use clean fuel (CNG / Electric), increase solar energy, reduce coal

## 📁 Dataset / Columns

| Column | Description |
| :--- | :--- |
| City | 26 Indian Cities |
| Date | (01-Jan-2015 to 01-July-2020) |
| PM2.5, PM10 | Particulate Matter (µg/m³) |
| NO, NO2, NOx, NH3 | Nitrogen compounds |
| CO | Carbon Monoxide |
| SO2, O3 | Sulphur Dioxide, Ozone |
| Benzene, Toluene, Xylene | VOCs |
| AQI | Air Quality Index |
| AQI_Bucket | Good, Satisfactory, Moderate, Poor, Very Poor, Severe |

## 🛠️ Tools Used

- Power BI Desktop
- DAX / Power Query
- Excel / CSV - Data Cleaning
