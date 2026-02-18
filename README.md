# 📊 Food Sales Monitoring Dashboard

## 📌 Project Overview

The **Food Sales Monitoring Dashboard** is an end-to-end data solution built using:

* SharePoint (Data Storage)
* Microsoft Forms / SharePoint Form (Data Entry)
* Power Automate (Automation)
* Power BI (Visualization & Reporting)

This project enables real-time monitoring of food sales data submitted through a form and automatically updates the Power BI dashboard.

## 🏗️ Architecture

User Form Submission
        ↓
SharePoint List (Data Storage)
        ↓
Power Automate (Trigger-based Refresh)
        ↓
Power BI Dataset Refresh
        ↓
Power BI Dashboard Update

## 🛠️ Technologies Used

* **SharePoint Online** – Data storage
* **Power Automate** – Automated dataset refresh
* **Power BI Desktop** – Data modeling & report creation
* **Power BI Service** – Publishing & dashboard hosting
* **GitHub** – Version control & documentation

## 📋 Features

✔ Form-based data entry
✔ Automatic SharePoint data storage
✔ Trigger-based Power BI dataset refresh
✔ Interactive dashboard with filters & slicers
✔ Sales analysis by:

* Category
* City
* Order Date
* Order Status

✔ Real-time business monitoring

## 🔄 Automation Logic

The system uses a **Power Automate Flow**:

Trigger:

> When a new item is created in SharePoint

Action:

> Refresh Power BI Dataset

This ensures that the dashboard updates automatically whenever new sales data is submitted.

## 📊 Dashboard Insights

The Power BI dashboard includes:

* Total Sales KPI
* Orders Count
* Sales by Category
* Sales by City
* Time-based analysis
* Status breakdown

## 🚀 How It Works

1. User submits sales data through the form
2. Data is stored in SharePoint List
3. Power Automate detects new entry
4. Power BI dataset refresh is triggered
5. Dashboard updates automatically

## 📂 Repository Structure

FoodSalesMonitoring/
│
├── PowerBI/
│   └── Food_Sales.pbix
│
├── PowerAutomate/
│   └── FoodSales_Automation.zip
│
├── Screenshots/
│   ├── form.png
│   ├── dashboard.png
│
└── README.md

## 📈 Business Value

* Eliminates manual refresh
* Provides near real-time reporting
* Improves decision-making
* Centralized data monitoring
* Scalable architecture



