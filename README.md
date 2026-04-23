# Claude AI + Power BI: Data Modeling & DAX using MCP

##  Project Overview

This project explores how AI can be integrated into real-world analytics workflows by combining **Claude AI** with **Power BI** using the **Model Context Protocol (MCP)**.

The goal was to automate and enhance **data modeling** and **DAX development** on a Swiggy dataset, shifting from manual BI development to an **AI-assisted workflow**.

---

##  Key Idea

Instead of manually building relationships, date tables, and DAX measures, this project uses **Claude AI + MCP** to:

* Understand the dataset
* Build a structured data model
* Generate DAX measures
* Suggest KPIs

---

##  Dataset Description

The project uses a Swiggy dataset consisting of 5 tables:

* `fact_orders` → Transactional data (central fact table)
* `dim_date` → Date-related attributes
* `dim_dish` → Dish details
* `dim_location` → Location data
* `dim_restaurant` → Restaurant information

---

##  Key Features

###  Automated Data Modeling

* Relationships automatically detected by AI
* Proper **Star Schema** created
* `fact_orders` used as the central table

###  Date Table Generation

* AI-generated Date table
* Includes **25+ columns**, such as:

  * Year
  * Month
  * Quarter
  * Week
  * Day Name
  * Fiscal attributes

### DAX Measures (75+)

* AI-generated measures grouped into KPIs:

  * Revenue Metrics
  * Order Metrics
  * Restaurant Performance
  * Time-based KPIs

---

## How MCP Works

```text
Claude AI
   ↓
MCP Connector (VS Code Extension)
   ↓
Power BI Semantic Model
```

MCP enables Claude to directly interact with the **Power BI model**, making responses context-aware.

---

## How AI Helped

Using Claude AI:

* Built relationships between tables
* Created a complete Date table
* Generated DAX measures
* Suggested KPI structure
* Reduced manual effort significantly

---

## Sample Prompts Used

```text
Connect to the Power BI file Swiggy_Claude_Report.

Create a date table from orders_date field from the dim_date table. 
Include all required date-related columns.

Create a data model from the tables and define relationships.

Create DAX measures for all possible KPIs from the dataset.
```

---

## Tech Stack

* Power BI Desktop
* VS Code (Power BI MCP Extension)
* Claude AI
* DAX
* Data Modeling

---

## 📸 Screenshots

### 🔹 MCP Setup in VS Code

![Setup](Screenshots/1.png)

![Setup](Screenshots/2.png)

![Setup](Screenshots/3.png)

![Setup](Screenshots/4.png)

---

### 🔹 Claude Prompt Interaction

![Setup](Screenshots/6.png)

![Setup](Screenshots/7.png)

### Date Table Structure

![Setup](Screenshots/8.png)

![Setup](Screenshots/9.png)

### 🔹 Data Model (Star Schema)

![Setup](Screenshots/17.png)

![Setup](Screenshots/10.png)

![Setup](Screenshots/11.png)

![Setup](Screenshots/12.png)

---

### DAX Measures Panel

![Setup](Screenshots/13.png)

![Setup](Screenshots/14.png)

![Setup](Screenshots/15.png)

![Setup](Screenshots/16.png)

---

## Key Learnings

* How to integrate AI with BI tools using MCP
* Automating **data modeling workflows**
* Using AI for **DAX generation and KPI design**
* Prompt-based interaction with analytics systems
* Moving from trial-and-error → structured workflow

---

## Project Focus

This project focuses primarily on:

* Data Modeling
* DAX Development
* AI-assisted analytics

(Not focused on visualization/dashboarding)
