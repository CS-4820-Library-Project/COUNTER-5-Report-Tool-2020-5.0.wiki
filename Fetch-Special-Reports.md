![Fetch Special Reports Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/FetchSpecialReportsHelp.png)

Fetch Special Reports is designed to help you generate custom "one-off" reports that take advantage of the granularity of attributes and metrics available in COUNTER R5. 

None of the reports generated in this tab will be added to the search database.

### Select Vendors
shows a list of all SUSHI R5 vendors in Manage Vendors. Check all vendors for which you would like the retrieve the custom reports as configured in the Report Type, Options, and Date Range fields.


### Select Report Type
Shows a list of all report types which have optional parameters. Only Master Reports can be selected, as Standard Views are by definition fixed combinations of attributes and metrics.

### Options
Shows the optional parameters available for the selected report type. Select any number of applicable parameters. "Show" checkbox determines if the data will be broken down by that attribute, whether or not you elect to also Filter to specific subsets for that attribute.  Filtering any attribute (other than "all") will also result in it being included as a "show" attribute, that is, being a data column in the report.

### Date Range
Begin Date / End Date. All months inclusive between the begin and end date will be retrieved. Note that many vendors will give an error if you attempt to request more than 12 consecutive months, but some will fulfill such a request.

### Report(s) will be saved to:
Provides you the opportunity to select whatever folder you want these reports to be saved in. Defaults to the "Other Directory" setting in the Settings tab.  The filenames will be determined by the vendor, report type, and date information you selected.

### Fetch Special Report button
Retrieves all reports according to the options selected on the page.