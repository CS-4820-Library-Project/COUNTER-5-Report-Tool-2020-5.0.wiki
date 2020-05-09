![Import Report Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/importReportsHelp.png)

The import report page is used to load any report in TSV format into the program. The data from that report will be added to the search database. This means that you can then search for data and include reports that may not have originally been fetched.

Vendors must have been added to Manage Vendors, although the only information needed there is the Vendor Name itself. Click the "non-SUSHI Vendor" checkbox when adding vendors that you have added only for use with Import Reports.

Important - this will replace any reports of the same vendor/report-type-year that you have previously harvested or uploaded.

This should only be used to import calendar-year reports that are fully compliant with the tabular COUNTER standards.

Start by selecting the vendor and report year.

For importing COUNTER 5 reports, simply select the report type, upload the file, and click on Import Selected Report.

For COUNTER 4 reports, select the type of report or group of reports to be uploaded.

Important: Each individual report will overwrite not only the standard view but also master report. That means if you upload a BR1, which creates a TR_B1 and master TR, then a BR2, which also creates a TR_B1 and TR master, you will lose all of the BR1 data.  Always use the multi-report (eg "BR1,BR2") upload options to combine the data properly.
As both book and journal data feed into the TR master report, if you have both, you need to use the long report type line that lists ALL of the BR and JR reports.  It will properly handle the lack of some of those reports (eg you have a BR2 and BR3 but not a BR1) and combine just the data for the files you select.
There is no option for uploading JR5 data because the JR5 did not provide monthly breakdowns required in COUNTER 5.

