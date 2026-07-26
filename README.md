# Data-Analytics-Project-1 🧹📊

## Project Title
E-Commerce Orders Dataset — Data Cleaning Project

## Objective
This project focuses on cleaning a raw e-commerce orders dataset (1200+ rows) containing multiple real-world data quality issues. The goal was to identify problems, apply appropriate fixes, and document every change made — resulting in a clean, consistent, and analysis-ready dataset.

## Dataset Overview
The dataset contains order-level information including:
- OrderID, Date, CustomerID
- Product, Quantity, UnitPrice, TotalPrice
- ShippingAddress, PaymentMethod, OrderStatus
- TrackingNumber, ItemsInCart, CouponCode, ReferralSource

## Issues Found & Fixed

| Issue | Action Taken | Rows Affected | Status |
|---|---|---|---|
| `CouponCode` had missing values (25.8% data was null) | Filled missing values with "No Coupon" to indicate no coupon was used | 309 | Resolved |
| `Date` column was stored as Excel serial numbers | Converted serial numbers to proper date format ("Month Date, Year") and added separate Year/Month columns | 1200 | Resolved |
| `TotalPrice` did not match `Quantity * UnitPrice` in some rows | Recalculated `TotalPrice` as `Quantity * UnitPrice` and rounded to 2 decimal places | 1200 | Resolved |
| Extra whitespaces, duplicates, and negative values | Checked numeric columns for duplicates/negatives (none found); trimmed extra whitespace in text columns | 0 | Resolved |
| `UnitPrice` and `TotalPrice` had inconsistent decimal points | Rounded both columns to 2 decimal places across all rows | 1200 | Resolved |

*(Full details available in the "Changed Log" sheet inside the Excel file)*

## Tools Used
- Microsoft Excel (formulas, data cleaning, formatting, conditional checks)

## Key Takeaway
Cleaning data is only half the job — documenting every change made is what makes a dataset trustworthy, transparent, and reproducible for future analysis.

## Files in this Repository
- `Data-Analytics-Project-1.xlsx` — Cleaned dataset with Changed Log sheet
- `README.md` — Project documentation

## Author
Feel free to connect with me on [LinkedIn](#) for more projects!
