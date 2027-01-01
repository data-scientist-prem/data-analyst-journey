# Sales Executive Dashboard (Excel)

An interactive Excel dashboard for 141 sales executives across 8 regions, built with pivot tables, pivot charts, a region slicer and a small VBA macro. I built it following Satish Dhawale's [Excel for Data Analyst](https://www.youtube.com/watch?v=XbyiTh-6k9Q) tutorial on YouTube, then reviewed the charts and replaced two of them.

## Data

The data comes from the [Excel files](https://github.com/SatishDhawale/Excel_For_Data_Analysis) that Satish Dhawale shares on GitHub for this course. I duplicated the sales sheet into my own workbook and worked on that copy. The dataset has 141 sales executives across 8 regions: Chennai, Delhi, Mumbai, Nagpur, Patna, Pune, Ranchi and Surat.

| Column | Meaning |
|---|---|
| Emp Code, Sales Executive, Region | Who the executive is and where they work |
| Day1 to Day5 | Number of sales on each of 5 days |
| Total Sales | Sum of Day1 to Day5 |
| Target | 500 sales for every executive |
| Target Hit % | Total Sales divided by Target |
| Away From Target % | 100% minus Target Hit % |

## What the dashboard shows

The dashboard has four panels. Each one is built from its own pivot table that keeps only 5 rows with a Top 10 value filter (Top 5 or Bottom 5):

1. **Dashboard 1:** top 5 executives by Total Sales, with a bar chart
2. **Dashboard 2:** bottom 5 executives by Total Sales
3. **Dashboard 3:** top 5 by Target Hit %, with a bar chart
4. **Dashboard 4:** top 5 by Away From Target % (the furthest from target), with a bar chart

Every executive has the same 500 target, so the Target Hit % ranking matches the Total Sales ranking. The % panels add how far each person is from the target.

A Region slicer at the top filters the panels. In the screenshot below, Patna is selected. Dashboards 1 to 3 then show the 17 Patna executives, while Dashboard 4 is disconnected from the slicer and still shows all regions (explained below). In Patna, Janardan Mishra has the most sales (355) and Raji Abraham the fewest (189).

## Chart review

My first version used a pie chart for Target Hit % and a line chart for Away From Target %. A pie chart splits one whole into parts, but the five Target Hit % scores (71%, 64.4%, 70%, 70.6%, 60.2%) add up to 336%. A line chart shows change over time, but these are five different people. I replaced both with bar charts and set the value axis of all three bar charts to start at 0, so the bar lengths match the values.

## The part I found most useful: checkboxes that connect the slicer

A slicer normally filters every pivot table connected to it. The tutorial's checkbox method lets the user choose which panels respond to it. The steps:

1. Add a checkbox above each panel and link it to a cell, so it gives TRUE or FALSE.
2. Record a macro that connects a pivot table to the slicer and disconnects it (Report Connections).
3. Edit the recorded VBA code with `If ... Else ... End If`, so each pivot table connects to the slicer when its checkbox cell is TRUE and disconnects when it is FALSE. I did this for all four pivot tables.
4. Assign the macro to every checkbox.

Now ticking or unticking a box connects or disconnects that panel from the slicer. In the screenshot, Dashboard 4 is unticked, so it still shows the top 5 across all regions while the other three show Patna. This makes it easy to compare one region against the whole company.

## Screenshots

![Dashboard with the Patna region selected](dashboard.png)

![Raw data sheet](raw-data.png)

## Files

- `Prem Gupta - Excel Dashboard.xlsm`: the workbook with the DASHBOARD sheet and the RAW DATA sheet. The checkboxes use a macro, so open it in Excel for Windows and click Enable Content if Excel asks. If Excel blocks the macro because the file came from the internet, close the file, right-click it in File Explorer, choose Properties, tick Unblock and open it again.

## Skills used

Pivot tables with top and bottom value filters, pivot charts, choosing the right chart type, slicers and report connections, form controls linked to cells, and a small VBA macro with If/Else logic.

## Author and contact

**Prem Gupta**, Data Analyst

- LinkedIn: [linkedin.com/in/gupta-prem](https://www.linkedin.com/in/gupta-prem/)
- Email: [premgupta1519@gmail.com](mailto:premgupta1519@gmail.com)
- More projects: [data-analyst-journey](https://github.com/data-scientist-prem/data-analyst-journey)
