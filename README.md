# 🛒 Amazon Sales Analysis | Power BI Dashboard

An interactive **Power BI dashboard** that analyses Amazon product sales across 8 categories (2019–2022) — tracking monthly and weekly trends, category performance, and the best-selling and most-reviewed products.

![Dashboard Overview](Screenshots/01_Dashboard_Overview.png)

---

## 📌 Project Overview

This project turns raw Amazon order data (**89,082 records**) into a clean, interactive dashboard. It gives a quick view of **Year-to-Date (YTD)** and **Quarter-to-Date (QTD)** performance and lets users slice the data by **Product Category** and **Quarter**.

## ❓ Problem Statement

Raw sales data is hard to read on its own. The business needs one dashboard that answers:

- How do sales change month by month and week by week?
- Which product categories bring in the most revenue?
- Which products lead in YTD sales, and which have the most customer reviews?

## 🎯 Project Objectives

- Build a **Sales by Month** line chart to show seasonality and growth trends.
- Build a **Sales by Week** column chart to spot short-term fluctuations.
- Build a **Sales by Product Category** table/heat map for a high-level category view.
- Build **Top 5 Products by YTD Sales** and **Top 5 Products by YTD Reviews** bar charts.
- Add **KPI cards** for YTD Sales, QTD Sales, YTD Products Sold, and YTD Reviews.
- Add **slicers** for Product Category and Quarter.

## 📂 Dataset Description

**File:** `Dataset/Amazon_Combined_Data.xlsx` (sheet: `Amazon_Data`)
**Size:** 89,082 rows × 6 columns | **Period:** 03 Jan 2019 – 31 Dec 2022

| Column | Description |
|---|---|
| Product Category | One of 8 categories (Men Shoes, Men Clothes, Camera, Toys, Car Accessories, Mobile & Accessories, Audio Video, Laptop) |
| Product Description | Product name / title |
| Price(Dollar) | Price of the product in USD (used as the sales value) |
| Number of reviews | Number of customer reviews |
| Shipment | Shipping information text |
| Order Date | Date of the order |

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, DAX measures, dashboard design |
| **Power Query** | Data cleaning and transformation |
| **DAX** | KPI measures (YTD, QTD), Date Table |
| **Microsoft Excel** | Source dataset |

## 🧹 Data Cleaning & Preprocessing

- Loaded the Excel dataset into Power BI and checked **data types** (Order Date as Date, Price and Reviews as numbers).
- Checked for **missing values** — none found in any of the 6 columns.
- Created a separate **Date Table** with Date, Month Name, Month Number, Quarter and Quarter Number.
- Built a **one-to-many relationship** between `Date Table` and `Amazon_Data` on the order date.
- Noted data-quality points: the **Shipment** column holds inconsistent text and is not used in the analysis; **33 records have a price of 0**.

### Data Model

![Data Model](Screenshots/03_Data_Model.png)

## 🔍 Exploratory Data Analysis (EDA)

| Metric | Value |
|---|---|
| Total records | 89,082 |
| Unique product descriptions | 67,942 |
| Date range | 2019 – 2022 |
| Median price | $46 |
| Average price | ~$94.5 |

**Records by category:** Men Shoes (23,228) · Men Clothes (22,946) · Camera (11,726) · Toys (11,403) · Car Accessories (9,571) · Mobile & Accessories (6,932) · Audio Video (2,191) · Laptop (1,085)

**Yearly sales (sum of price):** 2019 – $1.52M · 2020 – $3.10M · 2021 – $1.63M · 2022 – $2.18M

## 📊 Data Visualization / Dashboard

The dashboard (shown for **2022 YTD**) contains:

- **4 KPI cards:** YTD Sales, Quarterly-to-Date Sales, YTD Products Sold, YTD Reviews
- **Sales by Month** – line chart
- **Sales by Week** – column chart
- **Sales by Product Category** – table with colour-scale (heat map) formatting
- **Top 5 Products by YTD Sales** – bar chart
- **Top 5 Products by YTD Reviews** – bar chart
- **Slicers:** Product Category and Quarter

![Dashboard Overview](Screenshots/01_Dashboard_Overview.png)

### Interactive Filtering

Selecting a quarter and category updates every visual on the page. Example: **Quarter 1 + Camera**.

![Filtered View](Screenshots/02_Dashboard_Filtered_View.png)

## 💡 Key Insights & Findings

- 💰 **2022 YTD sales reached $2.18M** from **27.75K products sold** and **19.42M reviews**.
- 📈 **Sales rise sharply in the second half of the year** — September, November and December are the strongest months (each about $290K–$310K), roughly double the Jan–Aug level.
- 👟 **Men Shoes is the top category** with **43.18%** of YTD sales ($940K), followed by **Camera (22.62%)** and **Men Clothes (16.42%)**.
- 📉 **Mobile & Accessories is the weakest** category at only **1.80%** of YTD sales.
- 🗓️ **Q4 (QTD) sales were $811.09K**, about 37% of the year's sales.
- 📷 **Top YTD sales products** include Nikon, Atomos, Solid Gear, Canal Toys and Vince Camuto items — mostly cameras and shoes.
- ⭐ **Most-reviewed products** are dominated by **SanDisk memory cards** (three of the top five).
- 📊 Weekly sales stay low and steady until about week 35, then jump with high peaks in weeks 38–50.

## ✅ Business Recommendations

1. **Plan inventory and marketing for Q4** — September and November–December drive the biggest sales.
2. **Keep investing in Men Shoes and Camera** — together they give about 66% of sales.
3. **Review the Mobile & Accessories category** — improve pricing, bundles or promotions, or reduce stock.
4. **Run promotions in the slow months** (January, February) to smooth the sales curve.
5. **Bundle high-review products** such as SanDisk memory cards with cameras to increase basket size.

## 🏁 Conclusion

The dashboard gives a clear, interactive picture of Amazon product sales. It shows strong **seasonal growth toward year-end**, a **concentration of revenue in Men Shoes and Camera**, and the products customers review most. These insights can help a business plan stock, campaigns and category focus.

## 📁 Repository Structure

```
Amazon-Sales-Analysis-Power-BI-Dashboard/
│
├── Amazon_Sales_Analysis.pbix      # Power BI project file
├── Dataset/
│   └── Amazon_Combined_Data.xlsx   # Source data
├── Images/                         # Logo and background images used in the dashboard
├── Screenshots/                    # Dashboard and data model screenshots
└── README.md
```

## ▶️ How to Use

1. Download or clone this repository.
2. Open `Amazon_Sales_Analysis.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path to `Dataset/Amazon_Combined_Data.xlsx`.
4. Use the **Product Category** and **Quarter** slicers to explore the data.

## 👩‍💻 Author

**Sanika Deepak Shinde**
Data Analytics Enthusiast

## 🔗 Connect With Me

- 📧 Email: [sanikadeepakshinde@gmail.com](mailto:sanikadeepakshinde@gmail.com)
- 💼 LinkedIn: [linkedin.com/in/sanikadshinde264](https://linkedin.com/in/sanikadshinde264)
- 🐙 GitHub: [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

⭐ Thank you for visiting my repository!
