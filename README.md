# Air Quality Index (AQI) - Data Preprocessing Project

## 📊 Project Overview
This project focuses on preprocessing and cleaning daily Air Quality data for 26 cities in India from 2015 to 2020.
Source: CPCB (Central Pollution Control Board)

## 📁 Files in this Repository
- `Raw_Data.xlsx`
- `Data_Preprocessing.xlsx`
    - `Raw_Data` - Original data (29,531 rows)
    - `Cleaned_Data` - Cleaned data (29,531 rows)
- `README.md` - Project documentation

## 🧹 Data Preprocessing Steps
1.  **Filled Blank Values:** Blank values in PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, and Xylene were filled with the average value of that respective city.
2.  **Filled AQI_Bucket using IF Function:** Blank AQI_Bucket values were filled using Nested IF formula based on AQI value.
        - AQI > 400 = Severe
        - AQI > 300 = Very Poor
        - AQI > 200 = Poor
        - AQI > 100 = Moderate
        - AQI > 50 = Satisfactory
        - Else = Good
        - Formula Used: `=IF(O2>400,"Severe",IF(O2>300,"Very Poor",IF(O2>200,"Poor",IF(O2>100,"Moderate",IF(O2>50,"Satisfactory","Good")))))`
3.  **Decimal Formatting:** All numeric values were formatted to 2 decimal places (Example: 67.85)
4.  **Validation Done:** Duplicates = 0, Negative Values = 0, Blanks Remaining = 0

## 🛠️ Tools Used
- Microsoft Excel
- IF Function, AVERAGEIF, Format Cells

## ⚠️ Note
- Xylene data was missing for some cities, so the average shows as 0 for those cities. This is a limitation of the original data.
- 93 rows with AQI > 1000 are original outliers from the source data and were not deleted.

## ✅ Conclusion
After preprocessing, the dataset is now complete with 29,531 records and zero missing values. The data is now clean, consistent, and ready for analysis and visualization.
