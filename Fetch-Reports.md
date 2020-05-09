![Fetch Reports Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/FetchReportsHelp.png)

## Fetch All Reports
This section is used to retrieve every report available from every SUSHI R5 vendor you have provided account credentials for in Manage Vendors, for the selected year.

* The year selector box selects the calendar year of reports that will be retrieved. If the current year is selected, this will retrieve all available data through the month previous to the current month (e.g., if run in May, will attempt to retrieve data for January - April).
* Fetch All Reports button, retrieves all reports

## Advanced Fetch Reports

* Select Vendors, shows a list of all SUSHI R5 vendors from Manage Vendors. It does not include any that have the "non-SUSHI Vendor" checkbox selected in Manage Vendors. Check all vendors that you would like to retrieve reports for.
* Select Report Types, shows a list of all report types. Check all reports that you would like to retrieve. You will be notified in the output results if any selected reports are not supported for any particular selected vendors.
* Begin Date / End Date. All months inclusive between the begin and end date will be retrieved. Note that many vendors do not support a date range longer than 12 months, although some do.
If your date range is not a standard calendar-year, you will see an additional option to select where the report will be saved. Non-calendar year date ranges will not be added to the database, but are considered special "one-offs" for your use only.
* Fetch Selected Reports button retrieves the reports based on the selected vendor/report type/date range options.


***

## Fetch Reports Progress page
This page shows the results of every vendor in a list. By expanding the vendor you can see a more detailed description of the specifics of what has been downloaded. It will tell you which reports were successfully downloaded and which failed, as well as showing the file name of the report. 
Clicking on the filename will directly open that file using whichever program your operating system has set as its default for the TSV (tab-delimited) file type.  Clicking on the little folder symbol will open your operating system's "view folder contents" program in that folder (eg. File Explorer in Windows, Finder in Mac).
