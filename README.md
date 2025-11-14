# Blinkit Sales Analysis Dashboard

**Author:** Ankita Nademwar
**Project Duration:** 1 Sept 2025 – 25 Sept 2025
**Tool Used:** Microsoft Power BI
**Repository Purpose:**
To visualize and analyze sales performance across Blinkit outlets, item categories, fat content, ratings, and outlet characteristics.

---

##📊 Project Overview

This Power BI dashboard provides a unified analysis of Blinkit's sales data, including product-level performance, outlet type contribution, rating patterns, and category-wise sales.

The purpose is to help decision-makers understand customer buying behavior, outlet efficiency, and inventory performance through interactive analytics.

---

##🎯 Objectives

-To analyze **Blinkit’s overall sales**, item categories, fat content, and outlet features in a single dashboard.

-To track key metrics such as Total Sales, Number of Items, Average Sales, and Average Rating.

-To identify top-performing item categories, outlet sizes, and outlet locations.

-To enable detailed insights using slicers and interactive visuals.

---

##🧩 Data Details
|Source|	Description |
|-------|-----------------|
|data/Blinkit_Dataset.csv	|Raw Blinkit dataset including item types, outlet details, and sales metrics|

**Main Columns Used:**

-Item Type

-Outlet Size

-Outlet Location Type

-Outlet Type

-Fat Content

-Item Visibility

-Total Sales

-No. of Items

-Average Rating

-Establishment Year

---

##🧠 Data Model & Measures:
###Key Measures Created in Power BI:

-Total Sales: SUM(Sales[Total_Sales])

-No. of Items: SUM(Sales[Item_Count])

-Average Sales: AVERAGE(Sales[Total_Sales])

-Average Rating: AVERAGE(Sales[Rating])

###Simplified Data Model:

A single fact table was used (Blinkit Sales Data).
Date fields were derived from the dataset, and categorical columns were used as dimensions.

---

##🖥️ Dashboard Sections
Overview Dashboard (Single Page)

**1.Includes:**

**2.KPI Cards:** Total Sales, No. of Items, Average Sales, Average Rating

**3.Slicers:** Outlet Size, Outlet Location Type, Item Type

**4.Visuals:**

-Sales by Fat Content

-Sales by Outlet Location

-Item Type Sales Comparison

-Outlet Size Sales Distribution

-Establishment Year Trend

-Outlet Type Performance Table

---

##💡 Key Insights:

-Tier-3 locations contribute the highest revenue (~$472K).

-Medium-sized outlets outperform others with ~507K sales.

-Regular fat content items outperform low-fat items significantly.

-Snack Foods, Fruits & Vegetables, and Household items are top-selling categories.

-Customer rating averages remain consistent around 3.9 – 4.0, indicating stable satisfaction.

-Sales growth peaks around 2018, showing strong outlet expansion.

---

##🚀 Recommendations:

-Increase focus on Tier-3 and Medium-sized outlets, as they generate the highest returns.

-Strengthen inventory for top-selling categories to avoid stockouts.

-Provide offers and bundles for slower-moving categories.

-Improve visibility for low-performing outlet types through promotions or re-layout.

-Introduce seasonal forecasting models in the next phase to improve stock planning.

---

## 🗂️ Folder Structure

Blinkit-Sales-Dashboard/
├── data/                     # raw + cleaned datasets
├── powerbi/                  # .pbix file
├── docs/                     # report + screenshots
│   ├── Blinkit_summary_report.docx
│   └── screenshots/
├── ppt/                      # storytelling PPT
├── .gitignore
└── README.md


