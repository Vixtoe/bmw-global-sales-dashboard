# BMW Sales & Revenue Dashboard (2010–2024)
 
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
 
An interactive Power BI dashboard for global sales performance: revenue by region, volume by model, and powertrain mix over time. A Pandas script prepares the data, and a two-page report makes the numbers readable for non-technical stakeholders.
 
This repo is the Power BI half of a larger project. The weekly email report is built separately in the [n8n KPI workflow repo](#related-repository).
 
## Business questions
 
| Question | Where to find it |
| :--- | :--- |
| Which regions generate the most revenue, and is it concentrated or spread out? | Overview: Regional Revenue Performance |
| Which models account for the highest delivery volumes? | Overview: Powertrain Mix by Model |
| How is volume split between electrified (Electric + Hybrid) and combustion (Petrol + Diesel) vehicles? | Overview: Powertrain Mix Share |
| How do revenue, batch volume, and average price change from 2010 to 2024? | Overview: Year dropdown and KPI cards |
 
## Dashboard preview
 
![BMW Power BI Overview dashboard](screenshots/dashboard_preview1.png)
 
![How to Read This Report guide](screenshots/report_guide_preview.png)
 
## Report structure
 
| Page | Contents |
| :--- | :--- |
| **Overview** | Year dropdown, four KPI cards (Total Batch Revenue ($), Total Sales Volume, Average Batch Revenue ($), Average Vehicle Price ($)), Regional Revenue Performance, Powertrain Mix by Model (% of Sales Volume), and Powertrain Mix Share (EV/Hybrid). |
| **How to Read This Report** | A plain-language guide covering the business questions, how to filter and reset views, metric definitions, and the synthetic-data caveat. |
 
## Data
 
**Source:** Youssef Kandil, [BMW Sales 2010–2024 on Kaggle](https://www.kaggle.com/datasets/y0ussefkandil/bmw-sales2010-2024), licensed CC0 (public domain). 50,000 records.
 
The raw CSV (`BMW sales data (2010-2024).csv`) is not included. Download it as described in [Run it locally](#run-it-locally).
 
**Unit note:** Each row is a batch of vehicles, not a single car. Summing raw volume overstates real vehicles sold, so volume is reported as batch units, and averages and shares are used where possible.
 
## Metric definitions
 
The dashboard and the pipeline use the same definitions. If you change one, change the other.
 
| Metric | Definition |
| :--- | :--- |
| Total batch revenue | Sum of `Total_Revenue`, where `Total_Revenue = Price_USD × Sales_Volume` |
| Total sales volume | Sum of `Sales_Volume` (batch units, not vehicles) |
| Average batch revenue | Total batch revenue divided by the number of records |
| Average vehicle price | Simple mean of `Price_USD` (not revenue-weighted) |
| EV/Hybrid share | Sum of `Sales_Volume` where `Fuel_Type` is Electric or Hybrid, divided by total `Sales_Volume` |
 
## Key findings
 
- Total batch revenue for 2010–2024 is **$19.01T** (`$19,012,242,534,459`) across **253.38M** batch units. Average batch revenue is **$380.24M**, and the simple average vehicle price is **$75.03K**.
- Revenue is spread across all six regions, with no single region dominating.
- Volume is spread across 11 models. The top three (7 Series, i8, X1) account for 27.9% of units.
- Electric + Hybrid share is about **50.4%** overall and stays between **49.0%** and **51.3%** in every year from 2010 to 2024.
 
These patterns are consistent with the near-uniform distribution in the source data. See the limitations below.
 
## Project structure
 
```
.
├── process_bmw.py                              # Pandas pipeline
├── data/
│   └── bmw_digital_sales_2010_2024.csv         # processed output (generated)
├── BMW_Global_Sales_Executive_Dashboard.pbix   # Power BI report
├── screenshots/
│   ├── dashboard_preview.png
│   └── report_guide_preview.png
└── README.md
```
 
## Run it locally
 
**Requirements:** Python 3, pandas, and [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
 
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/y0ussefkandil/bmw-sales2010-2024) and save it in the project folder as `BMW sales data (2010-2024).csv`.
2. Install pandas:
   ```bash
   pip install pandas
   ```
3. Generate the processed file:
   ```bash
   python process_bmw.py
   ```
   This adds `Total_Revenue`, renames `Model` to `Vehicle_Model`, and writes `data/bmw_digital_sales_2010_2024.csv`.
4. Open `BMW_Global_Sales_Executive_Dashboard.pbix` in Power BI Desktop and refresh it so it loads the processed CSV.
 
**Check the total yourself:**
 
```bash
python3 -c "import pandas as pd; df = pd.read_csv('data/bmw_digital_sales_2010_2024.csv'); print(f\"{df['Total_Revenue'].sum():,.0f}\")"
```
 
The result should be `19,012,242,534,459`.
 
## Limitations
 
- The dataset is a static 50,000-row export, not a live feed.
- The dataset appears synthetic, with near-uniform distributions across regions, models, fuel types, and price ranges. Findings describe this file and demonstrate BI method, not BMW's real market performance.
- Total revenue here is batch revenue. It is not BMW's reported revenue, and absolute volumes are not comparable to BMW's figures.
- Average price is a simple mean of listed prices, not revenue-weighted.
- The `.pbix` may not match the processed CSV until it is refreshed.
 
## Possible extensions
 
- Year-over-year growth and forecast views
- Targets-versus-actuals page
- Row-level security by region
- Revenue-weighted average price
 
## Related repository
 
The automated weekly sales report, built on the same definitions, lives in [bmw-n8n-kpi-workflow](https://github.com/your-username/bmw-n8n-kpi-workflow).
 
## Author
 
Chanoudom Tann · [LinkedIn](https://www.linkedin.com/in/chanoudom-tann-bb4504210) · tannchanoudom@gmail.com
 
## License
 
MIT. See [LICENSE](LICENSE).
 
