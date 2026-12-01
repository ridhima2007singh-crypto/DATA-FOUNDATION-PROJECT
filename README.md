# EDA Insight Hub — Interactive Retail Sales Analysis Dashboard

**Project by:** Ridhima Singh  
**Roll No.:** 2501201044  
**Course:** BCA (AI&DS)

## About the project
EDA Insight Hub is an Exploratory Data Analysis project that studies retail sales transactions. It cleans the data, calculates key performance indicators, creates interactive charts, and generates automatic business insights.

## Files included
- `EDA_Insight_Hub_Retail_Sales_Dashboard.ipynb` — complete Google Colab notebook with cleaning, analysis, interactive filters, nine charts, automatic insights, and cleaned-data export.
- `EDA_Insight_Hub_Retail_Sales_Dataset.csv` — the retail sales dataset used by the notebook.
- `EDA_Insight_Hub_Presentation.pptx` — project presentation.
- `requirements.txt` — Python libraries used by the notebook.

## How to run (Google Colab)
1. Open https://colab.research.google.com/.
2. Choose **Upload** and upload `EDA_Insight_Hub_Retail_Sales_Dashboard.ipynb`.
3. In Colab, upload `EDA_Insight_Hub_Retail_Sales_Dataset.csv` when the notebook asks for it. If you upload the CSV to the Colab session first and keep its exact filename, the notebook can read it directly.
4. Run the notebook cell from top to bottom and allow the requested libraries/widgets to load.
5. Use the Region, Category, and Product dropdowns to filter the dashboard. The KPI cards and charts update for the selected filters.
6. The notebook exports `EDA_Insight_Hub_Cleaned_Data.csv` after cleaning.

## Libraries
Python, Pandas, NumPy, Plotly, and ipywidgets. The notebook uses Google Colab's file upload and widget support.

## Dataset fields
Order_ID, Order_Date, Customer_ID, Product, Category, Region, Quantity, Unit_Price, Discount_Percent, Revenue, Payment_Method.

## Important note
The figures shown in the presentation describe the dataset and cleaning results used when the slides were prepared. Re-run the notebook against the included CSV and use its actual output if you update or replace the dataset.
