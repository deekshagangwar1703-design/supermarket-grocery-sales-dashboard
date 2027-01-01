# Supermart Grocery Sales Dashboard

**Student:** Deeksha Gangwar | **Tool used:** Google Sheets

## 1. Project overview
This project analyzes retail sales data for Supermart to evaluate overall revenue, profitability, product performance, discounting impact, and geographic trends across 9,994 grocery orders. Built as an interactive executive summary dashboard in Google Sheets, it enables management to quickly identify top-performing categories, margin bottlenecks, and high-value regional markets without manually inspecting raw transaction logs.

## 2. Dataset
- **Source & Size:** 9,994 rows and 11 original columns (`Order ID`, `Customer Name`, `Category`, `Sub Category`, `City`, `Order Date`, `Region`, `Sales`, `Discount`, `Profit`, `State`).
- **Date Range:** January 2015 – December 2018.
- **Scope:** Covers all four business objectives from the project brief—Overall Sales Performance, Product & Sub-Category Performance, Profit & Discount Relationships, and Geographic Performance across Tamil Nadu.

## 3. Data preparation
- **Checks done:** Verified all 9,994 records for missing values, duplicate `Order ID` entries, and consistent text spelling across categories, sub-categories, and cities. Standardized mixed date formats (`MM-DD-YYYY` and `M/D/YYYY`) for accurate year-over-year aggregation.
- **Fields I created:** 
  - `Year` (`=ARRAYFORMULA(IF(F2:F9995="","",RIGHT(F2:F9995,4)))`) to track annual sales growth from 2015 to 2018.
  - `Discount Band` (`10%-15%`, `16%-25%`, `26%-35%`) to group promotional discount tiers and measure their impact on profit margins.
  - `Margin %` (`=Profit / Sales`) across all product, discount, and city summary tables.
- **How I treated cancelled and returned orders:** The dataset contains completed retail transactions with no order status or cancellation flags, so all 9,994 valid orders were retained in total revenue and profit calculations.

## 4. KPI definitions
- **Total Sales:** `=SUM(Data!$H$2:$H$9995)` → **$14,956,982**
- **Total Profit:** `=SUM(Data!$J$2:$J$9995)` → **$3,747,121**
- **Profit Margin %:** `=Total Profit / Total Sales` → **25.05%**
- **Total Orders:** `=COUNTA(Data!$A$2:$A$9995)` → **9,994**

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png.png)

## 6. Key findings
1. **Consistent Multi-Year Revenue Growth:** Total sales grew by **67.0%** over four years, rising steadily from **$2,975,599 in 2015** to **$4,977,512 in 2018**, while maintaining a strong **25.05%** net profit margin.
2. **Balanced Category Mix & Beverage Leaders:** Revenue is evenly distributed across all 7 categories (each contributing **13.6%–15.2%** of total sales), led by **Eggs, Meat & Fish ($2,267,401)** and **Snacks ($2,237,546)**. At the sub-category level, **Health Drinks ($1,051,439)** and **Soft Drinks ($1,033,874)** are the only products exceeding $1M in sales.
3. **High-Volume, Lower-Margin Sub-Categories:** **Cakes ($685,612 sales)** and **Spices ($672,876 sales)** generate substantial top-line revenue but yield lower profit margins (**23.83%**) compared to high-margin sub-categories like **Mutton (26.34%)** and **Fish (26.27%)**.
4. **Discount Resilience:** Profit margins remain stable across all discount tiers—**25.05%** for `10%-15%` discounts, **24.85%** for `16%-25%`, and **25.26%** for `26%-35%`—showing that promotional discounting drives volume without eroding unit profitability.
5. **Regional & City Concentration:** All orders occur within **Tamil Nadu**. **West ($4,798,743; 32.1%)** and **East ($4,248,368; 28.4%)** drive over **60%** of total sales, while **North ($1,254)** consists of a single order. **Kanyakumari ($706,764 sales)**, **Vellore ($676,550)**, and **Bodi ($667,177)** lead city-level revenue and profit.

## 7. Recommendations
1. **Optimize Margins on High-Volume Bakery & Spice Lines:** Review supplier costs or bundle **Spices** and **Cakes** (both at **23.83%** margin) with higher-margin items like **Health Drinks (25.44%)** or **Mutton (26.34%)** to lift overall store profitability without sacrificing sales volume.
2. **Scale Promotional Campaigns in Mid-Tier Cities:** Since higher discount tiers (`26%-35%`) maintain a **25.26%** profit margin while generating **$5.82M** in sales, run targeted discount promotions in lower-volume cities like **Trichy ($541,403)** and **Nagercoil ($551,435)** to accelerate customer order volume.
3. **Replicate West & East Category Playbooks in Central & South:** Expand inventory and marketing for **Eggs, Meat & Fish** and **Snacks**—Supermart's top-earning segments in the **West**—across **Central** and **South** branches to close the regional revenue gap.

## 8. How to use the dashboard
- The `Dashboard` tab organizes all four business objectives vertically alongside 9 visual charts (Pie, Line, Stacked Column, Bar, and Scatter plots).
- All summary tables and KPI cards are dynamically linked via `SUMIFS` and `MAP` formulas to the `Data` tab, updating automatically whenever underlying transaction records are updated.

## 9. Limitations
- **Single-State Coverage:** All 9,994 transactions occur within Tamil Nadu, limiting state-to-state geographic comparisons.
- **Missing Order Status & Cost Breakdown:** The dataset does not include returned/cancelled order flags, customer acquisition costs, or shipping/delivery expenses, which could affect net realized profit.
-
