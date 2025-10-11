🏥 Power BI Healthcare Analytics Dashboard: Patient Waiting List Analysis  

This project documents the comprehensive, nine-step development of a Healthcare Patient Waiting List dashboard in Power BI, utilizing publicly available data concerning both Inpatient and Outpatient categories.  

🎯 Business Objectives and Data Scope  
The dashboard was designed to meet specific stakeholder requirements:  

- Status Tracking: Track the current status of the patient waiting list.  
- Historical Analysis: Analyze the historical monthly trends for Inpatient and Outpatient categories.  
- Granular Detail: Conduct detailed, granular specialty level analysis and age profile analysis.  

Key Metric Requirements  
The data scope covers 2018 till 2021. Stakeholders primarily requested the Average Waiting List and Total Wait List Count.  
Due to the presence of outliers in few specialties, the Median Wait List metric was also incorporated, providing users with a crucial alternative perspective.  

🛠️ Structured Development Methodology  
The dashboard adhered to a rigorous nine-step professional development process:  

1. Requirement Gathering: Identified stakeholders, established point of contact, understood business objectives, conducted high-level data study (source, quality, volume), and defined the project scope (metrics, timelines).  
2. Data Collection: Used the Folder Connector to import multiple Excel files (four files per year for both Inpatient and Outpatient data) from a central folder into Power BI Desktop.  
3. Data Transformation and Modeling: Handled extensive cleaning, data consolidation, and relationship creation in Power Query Editor and Model View.  
4. Data Visualization Blueprint: Conducted a brainstorming session to finalize the visual structure, including the necessary KPI cards, trend charts, and filter placement.  
5. Dashboard Layout and Design: Focused on aesthetics, alignment (using Grid Lines and Snap to Grid), and utilizing a custom background PNG imported from PowerPoint.  
6. Adding Interactivity and Navigation: Implemented dynamic DAX measures, filtering controls, and custom navigation buttons.  
7. Testing: Verified functionality and data integrity.  
8. Sharing: Published the final report to Power BI Services (app.powerbi.com).  
9. Maintenance and Routine Refresh: Documented the process for future data refresh using the Power BI Desktop refresh button.  

⚙️ Data Transformation (Power Query) & Modeling  
Several critical steps were executed in Power Query to prepare the all data master table:  

- Data Consolidation: Separate Inpatient and Outpatient data files were combined into a single table named all data using the Append Queries as New function.  
- Column Alignment: A new Case Type column was manually created in the Outpatient table using Add Custom Column to ensure column headers matched for successful appending.  
- Cleaning for Consistency: The Transform > Format > Trim function was applied to remove unwanted spaces from Time band and Age Profile columns. Blank values were identified and replaced with 'No Input'.  
- Specialty Grouping: A separate mapping specialty CSV file was imported and modeled to group raw specialty names into broader categories (Specialty Group).  
- Model Relationships: A one-to-many relationship was established in the Model View between the mapping specialty table and the all data table using the specialty columns. The filter context flows from the smaller mapping table to the main data table. The original Inpatient and Outpatient tables were hidden from the Report View.  

🔢 Dynamic Measures (DAX)  
Key functionality relies on custom DAX measures to ensure dynamism:  

- Latest Month Wait List: Calculates the sum of Total Wait List filtered by the maximum (MAX) Archive Date present in the data.  
- PY Latest Month Wait List (Same Month Previous Year): Calculates the total wait list for the same month of the previous year using the EDATE function with a parameter of -12 months relative to the latest month's date. Note: + 0 was added to this measure to display 0 instead of a blank result when filters cause a drop-off in data.  
- AVG Median Wait List (Toggle Measure): Uses the SWITCH function to dynamically select between the calculated Average Wait List and Median Wait List measures, based on the user's selection in the custom slicer.  
- Dynamic Title: Uses the SWITCH function applied to the selected metric (Average/Median) to automatically change the chart title, providing explicit feedback to the user.  
- No Data Messaging: Custom measures utilize IF(ISBLANK(...)) logic to display the message "No data for selected criteria" on line charts instead of leaving the visual blank upon aggressive filtering.  

📈 Summary Page Visualizations  
The summary page includes three layers of analysis and an essential dynamic toggle:  

1. Top KPI Layer: Displays the Latest Month Wait List count versus the PY Latest Month Wait List count using Card visuals.  
2. Dynamic Middle Layer: These three charts are controlled by a custom-styled Tile Slicer (using a dummy table for Average/Median selection).  
   - Donut Chart: Visualizes patient waiting list breakdown by Case Type (Inpatient, Outpatient, Day Cases).  
   - Stacked Column Chart: Shows the relationship between Time Band and Age Profile against the dynamically selected metric (Avg/Median wait list).  
   - Multi-Row Card Grid: Displays the Top 5 specialties based on the dynamic Avg/Median metric. A Top N filter was applied using the Average Wait List measure.  
3. Bottom Trend Layer: Two separate Line Charts display the total wait list monthly trend. One shows Inpatient and Day Cases, and the second shows Outpatient. (Interaction Note: These bottom charts were specifically excluded from the Case Type filter interaction using Edit Interactions to maintain their defined view).  

🖼️ User Experience and Interactivity  
- Custom Tooltip/Drill Down: A hidden page named Drill Down was created and configured as a Report Page Tooltip. When hovering over the bottom line charts, this pop-up provides a detailed specialty group breakdown for that specific month without cluttering the main dashboard.  
- Page Navigation: An Information Button was added to the summary page with a Page Navigation action leading to the detail page. A Back Button was implemented on the detail page to return to the summary.  
- Filtering Controls: Slicers were implemented for Month (Date Scroll Bar), Case Type (Dropdown), and Specialty (Dropdown). The Select All option was enabled for dropdown slicers.  
- Detail Page Grid: The second page provides a detailed view using a Matrix Visual to summarize data at a granular level, using Case Type in the columns.  
- Sharing Security: Row Level Security (RLS) was mentioned as a critical step required before sharing data with stakeholders. Pages configured as tooltips (Drill Down) were hidden from users in the deployed service by right-clicking and selecting Hide Page before publishing.  
