[gemini-code-1796169518512.md](https://github.com/user-attachments/files/35713657/gemini-code-1796169518512.md)
# Project 1: Data Cleaning & Preparation 🧹

A structured data cleaning and quality assurance project performed on a raw 1,200-record e-commerce sales dataset (`Dataset for Data Analytics.xlsx`). The objective was to audit, standardize, and prepare raw transactional records for reliable downstream exploratory data analysis (EDA) and business intelligence reporting.

---

## 📋 Project Objectives
* **Identify Missing or Null Values:** Audit all fields for incomplete records and apply appropriate imputation strategies without distorting revenue metrics.
* **Remove Duplicates:** Verify record uniqueness across full rows and primary keys (`OrderID`, `TrackingNumber`).
* **Standardize Data Formats:** Fix display truncation, standardize date formats, validate numeric calculations, and ensure consistent text formatting across categorical fields.

---

## 📊 Dataset Overview
* **File:** `Dataset for Data Analytics.xlsx`
* **Dimensions:** 1,200 rows × 14 columns
* **Date Range:** January 1, 2023 – June 30, 2025
* **Key Fields:** `OrderID`, `Date`, `CustomerID`, `Product`, `Quantity`, `UnitPrice`, `ShippingAddress`, `PaymentMethod`, `OrderStatus`, `TrackingNumber`, `ItemsInCart`, `CouponCode`, `ReferralSource`, `TotalPrice`

---

## 🔍 Data Audit & Cleaning Workflow

| Check / Operation | Raw Dataset Findings | Cleaning Action Taken |
| :--- | :--- | :--- |
| **Missing Values** | **309 missing entries** (`25.75%`) found exclusively in `CouponCode` (orders placed without a promo code). All other 13 columns had 0 nulls. | Replaced blank/null values in `CouponCode` with `"None"` so categorical grouping remains accurate without dropping valid sales records. |
| **Duplicates** | **0 duplicate rows**, **0 duplicate `OrderID`s**, and **0 duplicate `TrackingNumber`s**. | Verified 100% record uniqueness across all 1,200 transactions. |
| **Date Formatting** | Date column displayed truncation (`#######`) due to column width and included redundant `00:00:00` timestamps. | Adjusted column formatting and standardized dates to clean calendar formats (`DD-MM-YY` / `YYYY-MM-DD`). |
| **Calculation Integrity** | Checked whether `TotalPrice` matched `Quantity × UnitPrice` across all records. | Confirmed **0 calculation mismatches** across all 1,200 orders. |
| **Text & Categories** | Checked `Product`, `PaymentMethod`, `OrderStatus`, and `ReferralSource` for trailing spaces or inconsistent casing. | Confirmed clean, standardized categorical labels across all fields. |

---

## 📈 Cleaned Dataset Summary Statistics

* **Total Valid Orders:** 1,200
* **Quantity per Order:** Mean = `2.95` | Median = `3` | Range = `1 – 5`
* **Unit Price:** Mean = `$356.41` | Median = `$364.21` | Range = `$11.39 – $699.93`
* **Items in Cart:** Mean = `5.49` | Median = `5` | Range = `1 – 10`
* **Total Order Price:** Mean = `$1,053.97` | Median = `$823.62` | Range = `$11.39 – $3,456.40`

---

## 🛠️ Tools & Techniques Used
* **Microsoft Excel:** Find & Replace (`Ctrl + H`) for bulk null imputation, column auto-fitting, custom date formatting, and duplicate verification.
* **Python (`pandas`) *(Optional Verification)*:** Automated schema profiling, null auditing, and mathematical integrity checks (`TotalPrice == Quantity * UnitPrice`).

---
