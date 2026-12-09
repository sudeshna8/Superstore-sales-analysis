# Superstore-sales-analysis
An exploratory analysis of retail sales data from a US superstore (2015-2018). I used Excel PivotTables and charts to find which categories and regions sell the most, and how sales change over time.
Business Questions
Which product category has the highest sales?
Which region has the highest sales?
How do sales change by month and year, and when are the peak months?
Dataset
Source: Superstore Sales dataset (Kaggle)
Period: 2015 to 2018
Size: [add number of rows] rows
Key columns: Order_Date, Region, Category, Sub_Category, Product_Name, Sales
Total sales in the dataset: $2,261,537
Tools
Microsoft Excel (PivotTables, PivotCharts, Text to Columns, Number Formatting)
Process
Loaded the CSV file into Excel and saved it as .xlsx.
Cleaned the data:
Converted Order_Date from text to real dates (Text to Columns, DMY format).
Checked for duplicates and blank cells.
Built PivotTables for category, region, and month/year, using the sum of Sales.
Created charts (column charts and a line chart) for each PivotTable.
Wrote findings based on the results.
Findings
1. Sales by Category

Category chart

Category	Total Sales	Share
Technology	$827,456	36.6%
Furniture	$728,659	32.2%
Office Supplies	$705,422	31.2%

Insight: Technology is the top-selling category. The three categories are fairly close, so sales are well balanced across the product range.

2. Sales by Region

Region chart

Region	Total Sales	Share
West	$710,220	31.4%
East	$669,519	29.6%
Central	$492,647	21.8%
South	$389,151	17.2%

Insight: West and East together make up over 60% of sales. South is the weakest region at about 17%, which suggests room to grow there.

3. Monthly Sales by Year

Monthly chart

Year	Total Sales
2015	$479,856
2016	$459,436
2017	$600,193
2018	$722,052

Insights:

Sales grew about 50% from 2015 to 2018, after a small dip in 2016.
Sales are strongly seasonal. September to December generates about 52% of total sales, with November the strongest month (the best single month was November 2018, about $118K).
January and February are the weakest months.
The same pattern repeats every year.
Recommendations
Plan ahead for the peak season. Prepare inventory and marketing campaigns before September.
Smooth out slow months. Run promotions in January and February to lift sales.
Investigate the South region. Find out why it lags behind and test targeted campaigns.
Keep investing in Technology, the leading category, while looking for growth in Office Supplies.
Limitations
The dataset has no Profit column, so this analysis covers sales (revenue) only, not profitability.
Results describe past data and do not predict future sales.
