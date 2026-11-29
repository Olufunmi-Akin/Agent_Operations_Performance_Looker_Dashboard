# User Operations & Performance Dashboard (Looker)

**Tools Used:** Looker (Pro Data Model — users_all Explore) • Operational BI • GitHub 

**Data Confidentiality Note:** Because this dashboard was built using live corporate data models during a Data Analytics Internship, proprietary dashboard screenshots and user-level records are omitted to maintain strict company data privacy. All data architecture, interactive filter logic, KPI definitions, and operational impact are documented below. 

### Project Objective

The goal of this project was to design and deploy a centralized **User Operations & Performance Dashboard** in Looker that consolidates agent distribution, field inventory/stock holdings, product sales, and role-based user segmentation into a single self-service reporting hub for operations and data teams. 

### Data Source & Architecture

* **Explore & Model:** users_all Explore within Looker's **Pro Data Model**.
* **Entity Relationships:** Joins core agent/user profiles (including **Angaza ID**, role assignments, creation dates, and archived status) with nested geographical hierarchies, field stock levels, and product sales records.

### Dashboard Architecture & Interactive Filters

Engineered dynamic cross-filtering controls enabling stakeholders to slice operational metrics from global country views down to individual field agents: 

* **Multi-Level Geographical Hierarchy:** Country → Zone → Region → Area
* **User & Lifecycle Attributes:** Role, Created Date, User Angaza ID, and Archived Status (Active vs. Archived)
* **Inventory Thresholds:** Number of Stock Held

### Core KPIs & Visualizations Included

1. **Workforce & Role Segmentation:** Total users broken down by **Role** and **Country**, plus dedicated visibility into internal **Data Team** user accounts.
2. **Sales & Pipeline Activity:** Total **Products Sold** and total active **Prospects** tracked across territories.
3. **Field Inventory Oversight:** Total **Stock Held** across agents and regions to monitor inventory allocation and prevent stockouts or idle stock.

### Key Deliverable

* **User Operations & Performance Dashboard:** An interactive, production-ready Looker dashboard built on the users_all Explore for cross-functional operational monitoring.

### Business Impact

* **End-to-End Field Visibility:** Unified user demographics, regional hierarchies, stock holdings, and sales output into one centralized source of truth.
* **Improved Inventory & Workforce Planning:** Enabled operations managers to monitor agent-level stock distribution, identify prospect pipelines, and support hiring and territory allocation decisions.
* **Audit & Governance Support:** Provided the data team with instant filtering on archived accounts, Angaza IDs, and internal team profiles for cleaner user governance.
