📊 Retail Sales Performance Dashboard

An end-to-end data analytics project that uses Python for data cleaning and preparation and Power BI for interactive dashboarding, to uncover revenue trends, top markets and key customers in retail sales data.

Show Image Show Image Show Image Show Image

📌 Table of Contents
Project Overview
Business Questions
Tech Stack
Dataset
Project Workflow
Dashboard Preview
Key KPIs
Key Insights
Recommendations
Repository Structure
How to Run
Certification
Future Improvements
Author
📖 Project Overview

Retail businesses generate large volumes of transaction data, but the value only appears when that data is turned into clear, decision-ready insights. This project analyses retail transaction data across two years (2010 and 2011) and presents the results in a single interactive Power BI dashboard.

The dashboard lets stakeholders:

Track monthly revenue trends and spot seasonality
Identify the best-performing countries
Find the highest-value customers
View geographic revenue distribution on a map
Switch between years using an interactive year slicer
❓ Business Questions
What is the total revenue, and how does it change month by month?
Which month performs best, and why?
Which countries contribute the most revenue?
Which customers are the most valuable?
How can the business plan stock and marketing around peak periods?
🛠 Tech Stack
Tool	Usage
Python (Pandas, NumPy)	Data cleaning, transformation, revenue calculation
Power BI	Data modelling, DAX measures, interactive visuals
DAX	KPI measures (Total Revenue, Best Month, Best Country)
GitHub	Version control and documentation
🗂 Dataset

The data consists of retail transactions with fields such as:

Column	Description
InvoiceNo	Unique invoice / order number
StockCode / Description	Product identifier and name
Quantity	Units purchased
InvoiceDate	Date and time of the transaction
UnitPrice	Price per unit
CustomerID	Unique customer identifier
Country	Customer's country
Revenue (engineered)	Quantity × UnitPrice

📝 Add your dataset source link here (e.g. Kaggle / UCI Online Retail dataset) and update the column list if your file differs.

🔄 Project Workflow
Raw Transaction Data
        │
        ▼
Python ──► Remove duplicates & nulls, fix data types,
           handle cancellations/returns, create Revenue column
        │
        ▼
Power BI ─► Import cleaned data, build date & measures (DAX)
        │
        ▼
Dashboard ─► KPI cards, trend chart, country ranking,
             customer ranking, map, year slicer
        │
        ▼
Insights & Recommendations
📊 Dashboard Preview

Retail Sales Performance Dashboard

Dashboard components

Visual	What it shows
KPI cards	Best Month, Total Revenue, Best Country
Year slicer	Filter the whole report by 2010 or 2011
Monthly Revenue Trend	Revenue by month (area/line chart)
Revenue by Country	Ranked bar chart of top markets
Revenue by CustomerID	Top customers by revenue
Country and Revenue map	Geographic revenue distribution
📈 Key KPIs
Metric	Value
💰 Total Revenue	8.98M
📅 Best Month	November
🌍 Best Country	Netherlands
🏆 Top Customer (ID 14646)	0.27M
💡 Key Insights
Strong seasonality — revenue climbs steadily from September (1.02M) through October (1.07M) to a peak of 1.46M in November, the best month of the year.
Netherlands is the top market in the country ranking at 276K, followed by EIRE (254K), Germany (207K) and France (188K).
Top 5 countries drive the bulk of international revenue; markets like Switzerland, Spain, Belgium, Sweden and Norway each contribute less than 60K.
Customer revenue is concentrated — the top customers (IDs 14646, 18102, 17450) generate between 0.19M and 0.27M each, far above the rest of the top 10 (~0.06M–0.13M).
Early-year revenue is steady at roughly 0.5M–0.7M per month between January and August before the pre-holiday surge.
December shows a sharp drop (0.43M), which likely reflects incomplete data for the month rather than a real decline — worth validating against the dataset's end date.
🚀 Recommendations
Plan inventory and staffing for Q4 — stock up and increase marketing spend from September to capture the November peak.
Build loyalty programmes for top customers — a small group generates a large share of revenue, so retention is critical.
Expand in high-performing international markets such as the Netherlands, EIRE, Germany and France.
Test campaigns in low-revenue markets (Switzerland, Spain, Belgium, Sweden, Norway) to find growth opportunities.
Run off-season promotions in the slower months (February, April) to smooth out revenue.

▶️ How to Run
Clone the repository
bash
git clone https://github.com/<your-username>/retail-sales-dashboard.git
cd retail-sales-dashboard
Install dependencies
bash
pip install pandas numpy jupyter
Run the notebook in python/ to clean the data and export the cleaned file.
Open the dashboard — launch dashboard/Retail_Sales_Dashboard.pbix in Power BI Desktop and update the data source path if prompted.
🎓 Certification

This project was completed alongside the Tata – Data Visualisation: Empowering Business with Effective Insights job simulation on Forage, which covered:

Framing the business scenario
Choosing the right visuals
Creating effective visuals
Communicating insights and analysis

🔗 Add your certificate verification link here.

🔮 Future Improvements
Add RFM customer segmentation (Recency, Frequency, Monetary).
Include product-level analysis (top-selling products and categories).
Add year-over-year growth and month-over-month % change measures.
Replace the map visual with a newer Azure Map / Filled Map visual.
Build sales forecasting using time-series models.
Publish the report to Power BI Service.
👤 Author

Sooraj Gupta 📧 your.email@example.com 🔗 LinkedIn | 💻 GitHub

⭐ If you found this project useful, please consider giving it a star!
