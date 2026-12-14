# Air Quality Index Analysis - India (2015-2020)

## 📊 Dashboard Overview
An interactive Power BI dashboard analysing Air Quality (AQI) across 26 Indian cities over 6 years.

- **Total Records:** 29,531 days
- **Period:** 2015-2020
- **Cities:** 26 cities
- **Source:** CPCB (Central Pollution Control Board)

## 📸 Dashboard Preview

![Page 1 - Air Quality Index Of Cities](Dashboard_page1.png)

![Page 2 - Breathing India](Dashboard_page2.png)

## 📄 Pages

### Page 1 - Air Quality Index Of Cities
- City-wise AQI comparison (Bar Chart)
- Quarter-wise trend (Line Chart)
- AQI Bucket distribution (Donut Chart)
- KPI Cards - Average PM2.5 and % Unsafe Days
- Slicers - City & Year

### Page 2 - Breathing India
- 7 Key Insights with numbers
- Storytelling page - Why North India is more polluted, Winter effect, COVID effect

## 🔍 Key Insights

### 1. Ahmedabad Is The Most Polluted City
- Ahmedabad has the highest Average AQI: 452.1 - Severe category
- Out of 1334 days of data, 638 days (47.8%) were Severe
- Reason: Industrial pollution, textile and chemical factories, and dust from construction
- Followed by Delhi (259.5), Patna (240.8), Gurugram (225.1), Lucknow (218.0)

### 2. North India Is More Polluted Than South India
- Top 5 polluted cities are all in North / West India
- South cities like Thiruvananthapuram (75.9), Coimbatore (73.0), Bengaluru (94.3) are much cleaner

### 3. Aizawl Is The Cleanest City
- Aizawl has the lowest average AQI: 34.8 - Good
- 75% of days are Good. Shillong (53.8) is the second cleanest
- Reason: Less industries, more trees, less vehicles

### 4. Winter Is The Most Dangerous Season
- November is the worst month - Average AQI 235
- January (225.5) and December (222) follow
- Best month is July (124.4) - Monsoon rain washes the pollution
- Reason: Cold air traps pollution, plus Diwali crackers and stubble burning

### 5. Only 4.5% Days Are Good
- Out of 29,531 days, Good days account for only 4.5%
- Moderate days account for 39.5%
- Poor + Very Poor + Severe = 26.7%
- This means 1 in 4 days is dangerous for breathing

### 6. COVID Lockdown Cleaned The Air
- Average AQI in 2016 was 205, in 2020 it dropped to 114
- Reason: COVID lockdown stopped vehicles and factories
- This proves that if we control pollution, the air can become clean

### 7. PM2.5 & CO Are The Main Culprits
- Correlation with AQI:
    - CO: 0.70
    - PM2.5: 0.61
- Average PM2.5: 66.23 µg/m³
- Unsafe Days: 66.15%
- This means vehicle smoke, factory smoke, and dust are the main reasons for pollution

## ✅ Recommendations

### For Government
- Strict control on stubble burning in Punjab / Haryana
- Promote electric vehicles in Delhi-NCR
- Increase green cover in North India

### For People
- Wear N95 mask on high AQI days (AQI > 200)
- Use air purifier in winter
- Avoid morning walk when AQI is Severe

### For Industries
- Install pollution control equipment
- Shift to cleaner fuel

## 📁 Dataset / Columns
- City, Date, PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, Xylene, AQI, AQI_Bucket, Unsafe Days

## 🛠️ Tools Used

### Power BI Desktop - Dashboard
- Power Query - To load Cleaned_Data
- Calculated Column:
    - `Unsafe Days` - Marked as Unsafe if AQI > 100
- Measures / Cards Used:
    - Amount Of Most Toxic Particle - Average PM2.5 = 66.23 µg/m³
    - Percentage Of Unsafe Days = 66.15%
- Visuals Used:
    - KPI Cards - PM2.5 (66.23), Percentage Of Unsafe Days (66.15%)
    - Bar Chart - Air Quality Index Of Cities
    - Line Chart - Air Quality Index Each Quarter
    - Donut Chart - Air Quality Bucket (Total 29.531K rows)
    - Slicers - City & Year (2015-2020)
    - Text Box - Insights 1 to 7 (Page 2 - Breathing India)

### Microsoft Excel - Data Cleaning
- `=AVERAGEIF()` - To fill blank values with city-wise average
- `=IF()` - Nested IF to fill AQI_Bucket
- Format Cells - All values to 2 decimal places

## ✅ Conclusion
Out of 29,531 days, 66.15% days were unsafe. North India is highly polluted, especially in winter. Cleanest city is Aizawl. COVID lockdown proved air can be cleaned if traffic and industry pollution is controlled.
