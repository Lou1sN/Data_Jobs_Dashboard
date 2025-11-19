# Data Jobs Dashboard - POWER BI

![Dashboard Preview]({865D4990-C9BD-4F5F-A76E-C0C02AB5C0A6}.png)
---

## Introduction:

This dashboard was created to follow a tutorial by Luke Barousse.

### Dashboard File
You can find the file for the dashboard here: [`Data_Jobs_Dashboard.pbix`](Data_Jobs_Dashboard.pbix).  

## Skills Showcased

This project was a journey through key Power BI features. Here's a look at what we mastered:

-   **⚙️ Data Transformation (ETL) with Power Query:** Cleaned, shaped, and prepared the raw data for analysis by handling blanks, changing data types, and creating new columns.
-   **🧮 Implicit Measures:** Formulated measures to derive key insights and KPIs like `Median Yearly Salary` and `Job Count`.
-   **📊 Core Charts:** Utilized **Column, Bar, Line,** and **Area Charts** to compare job counts and track trends over time.
-   **🗺️ Geospatial Analysis:** Leveraged **Map Charts** to visualize the global distribution of jobs.
-   **🔢 KPI Indicators & Tables:** Used **Cards** to display key metrics and **Tables** to provide granular, sortable data.
-   **🎨 Dashboard Design:** Designed an intuitive and visually appealing layout, exploring both common and uncommon chart types to best tell the data story.
-   **🖱️ Interactive Reporting:**
    -   **Slicers:** To dynamically filter the report by Job Title.
    -   **Buttons & Bookmarks:** To create a seamless navigation experience.
    -   **Drill-Through:** To navigate from a high-level summary to a contextual, detailed view.
---

## Dashboard Overview

*This report is split into two distinct pages to provide both a high-level summary and a detailed analysis.*

### Page 1: High-Level Market View

![Data Jobs Dashboard Page 1](../Resources/images/Project1_Dashboard_Page1.gif)  

This is your mission control for the data job market. It showcases key KPIs like total job count, median salaries, and top job titles to give you a quick understanding of what's happening in the job market at a glance.

### Page 2: Job Title Drill Through

![Data Jobs Dashboard Page 2](../Resources/images/Project1_Dashboard_Page2.gif)  

This is the deep-dive page. From the main dashboard, you can drill through to this view to get specific details for a single job title, including salary ranges, work-from-home stats, top hiring platforms, and a global map of job locations.

---
## Page 2 - Drill Through

![Drill Through Page]({E8180F88-C593-401D-A8CE-E28EE19DAD70}.png)
---

### Notes from Obsidian

Format > Edit Interactions:

- Good to switch pie/doughnut charts to "filter", so it makes more sense.

Tables:
- "Don't Summarise" used in Yearly Salary as number adds any with same job title and company


Matrix:
- Rows > Conditional Formatting > Data Bars
	- Creates bars within the cell
- Rows > Conditional Formatting > Icons
	- Set icons somewhere in cell for conditions

(Table/Matrix) Insert > Spark Line
- Similar to line graph (can also be visualised as column graph ) - Y = e.g. job count, X = e.g. over time


KPI Visual:
- Good for: You have SALES data and you have TARGET SALES data.


Slicers:
- Visual options = Vertical List, Grid, Dropdown
- Check "Multi-select with CRTL"
- "Single Select" available if want to show only one at a time ever
- Check "Show Select All"

- View > Sync Slicers > (Select Table). Shows pages where is synced and visible
- View > Selection. Shows what is on a page (in case slicer etc in invisible)

- "Apply All Slicers" - clear and updates all visuals at once. Can help with huge datasets taking a while to load.

Bookmarks:
- Can select what the bookmark will save (e.g. Data, Display)
	- Display - hide or display certain objects
- Check Bar & Column page to demo well.



## **Best Practices:**

- Planning
	- What problem are we trying to solve?
	- Who are you designing this for?

	- Example:
		- Job Seekers, Job transitions, job swappers.
		- Those looking for data roles often struggle because information about the job market is scattered.
		- There's no single, easy way to quickly grasp the overall trends of the market, typical compensation levels, and general job quality.
- Drill-Through page (e.g. focus on specific job titles)
	- Scroll down to "drill through" section of visualisation. Then puts back arrow in corner, too,
