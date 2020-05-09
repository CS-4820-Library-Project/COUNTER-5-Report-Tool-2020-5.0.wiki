![Visual Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/VisualHelp.png)

The Visual page allows you to create basic Excel charts or graphs using the information stored in the database. 
Its output includes the entire Excel spreadsheet including the chart, so you can make further modifications as desired.

Its parameters are more limited than the Search function, but also offers two aggregating options, for cost ratios, and "top #" lists.

Start by selecting the report type as that changes other options below.

When selecting your year range, make sure that the data you are looking for has already been added into the database either by fetching the reports or importing them.  You will get an error if there is no data that matches your selections.

Note that if you choose a multi-year range and then choose one of the aggregating Calculation Types (top # or cost ratio) the data will be calculated for the entire date range, not broken down by year.

Select the type of chart you want from Chart Type followed by Calculation Type. Calculation Type is how you want to display the data along the main axis.  If you select Top #, the option to select the particular platform/database/title/item will be grayed out, so always select Calculation Type before moving further down the form.

You can select any number you want for Top# but consider that many charts become unreadable with too many data points. However you can use this to generate a much bigger "top" list as a spreadsheet table and then ignore the chart.

If you select Cost Ratio, you then need to also select whether you want it to use the Cost in Original Currency, the Cost in Local Currency, or Cost in Local Currency with tax, the three metrics you would have entered in the Costs table.

You can customize your chart by entering Chart Title, Horizontal Axis Title and Vertical Axis Title. You will also be able to edit these in the resulting Excel file.

Select the Vendor you are interested in, and the corresponding platform/database/title/item to retrieve (if not using Top #). 

Select the Metric_Type corresponding to the metric you want to chart.  This list will change depending on the report type selected above.

Finally decide if you want it to immediately open the resulting Excel file, open the containing folder, or both, when it finishes.

After you click on Create Chart, you will get your operating system dialogue to choose the folder and filename to save the spreadsheet in.








