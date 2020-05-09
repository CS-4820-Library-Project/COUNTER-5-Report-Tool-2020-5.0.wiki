![Import Report Help Image](https://github.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/blob/master/images/import-report-updated.png)

The import report page is used to load a COUNTER-compliant R4 or R5 report in TSV format. The data from that report will be added to the search database. This means that you can then search for data that were not available by SUSHI R5 harvesting.

Vendors must have been added to Manage Vendors, although the only information needed there is the Vendor Name itself. Click the "non-SUSHI Vendor" checkbox when adding vendors that you have added only for use with Import Reports.

Important - this will replace any reports of the same vendor/report-type-year that you have previously harvested or uploaded.

This should only be used to import calendar-year reports that are fully compliant with the tabular COUNTER standards.

Start by selecting the vendor and report year.

For importing COUNTER 5 reports, simply select the report type, upload the file, and click on Import Selected Report.

For COUNTER 4 reports, select the type of report or group of reports to be uploaded.

Important: Each individual report will overwrite not only the standard view but also master report. That means if you upload a BR1, which creates a TR_B1 and master TR, then a BR2, which also creates a TR_B1 and TR master, you will lose all of the BR1 data.  Always use the multi-report (eg "BR1,BR2") upload options to combine the data properly.
As both book and journal data feed into the TR master report, if you have both, you need to use the long report type line that lists ALL of the BR and JR reports.  It will properly handle the lack of some of those reports (eg you have a BR2 and BR3 but not a BR1) and combine just the data for the files you select.
There is no option for uploading JR5 data because the JR5 did not provide monthly breakdowns required in COUNTER 5.

### More about COUNTER 4 conversion:
There is no way to perfectly convert R4 to R5 as the metrics are different.
Here are the heuristics used by this program:

**PR conversion:**

* PR1 regular search + federated search = Searches_Platform in both PR and PR_P1 reports
* Greater (reporting_period_total) of Record_Views OR Report_Clicks = Total_Item_Investigations in PR master

**DR conversion:**

DB1 -> DR_D1
* Regular Searches = Searches_Regular
* Searches_federated-and-automated = Searches_Automated
* Greater (reporting_period_total) of Record_Views OR Report_Clicks = Total_Item_Investigations

DB2  -> DR_D2

* Access denied: concurrent/simultaneous user licence limit exceeded = Limit_Exceeded
* Access denied: content item not licenced = No_License

**BR conversion:**

* BR1 = TR_B1 Unique_Title_Requests
* BR2 = TR_B1 Total_Item_Requests
* BR3 = TR_B2
* Access denied: concurrent/simultaneous user licence limit exceeded = Limit_Exceeded
* Access denied: content item not licenced = No_License

There is no R4 equivalent of the TR_B3

**JR conversion:**

* JR1 = TR_J1 Total_Item Requests
* JR2 -TR_J2
* Access denied: concurrent/simultaneous user licence limit exceeded = Limit_Exceeded
* Access denied: content item not licenced = No_License

There is no R4 equivalent of TR_J3

There is no way to convert JR5 into R5 because of the lack of monthly data
