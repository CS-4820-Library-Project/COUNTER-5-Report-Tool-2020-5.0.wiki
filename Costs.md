![Costs Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/CostsHelp.png)

The costs page allows for cost data to be added to or removed from the database. 
This is used primarily in the Visual feature for calculating cost ratios.

## Viewing previously entered cost data

Select report type, vendor, and item (database, platform, or title). All items that have previously-entered costs (regardless of time period) will be displayed in bold in the item pulldown list.

All of the cost sets (date range, cost data) will be displayed in the Available Costs pulldown.

## Adding cost data to or removing cost data from the database by individual data entry

Select a report type. If you select TR master report, the system may take awhile to respond as it is looking up all of the titles in the database to populate the title pulldown, but just wait for it.

Select a vendor.

Select a date range.  The default is a calendar year, but you can select any arbitrary start month/year, end month/year that corresponds to the scope of the cost you will report. It does not have to be a 12-month period.

Select a name (for DR, database; for IR, item; for PR, platform; for TR, title). Names that already have costs data for the selected year appear in bold.

* Enter the cost in the original currency (capped at 999999999.99).

* Select or enter the original currency. Note that the default is set in Settings.  This may be the same as the local currency but it must be set.

* Enter the cost in the local currency (capped at 999999999.99).

* Enter the cost in the local currency with tax (capped at 999999999.99).

All these fields must be filled to add data to the database. The criteria for filled are that the costs are greater than zero and there is an original currency entered. To remove data from the database, all costs must be set to 0 and the original currency field must be empty. You can easily clear all the fields using the **Clear** button.

If you edited non-zero costs and want to go back to the costs that were in the database for that entry after making a change and before saving, you can click the **Refresh Costs** button. Once you click on Save Costs, that data is not recoverable.

To send your addition/removal request to the database, click the **Save Costs** button.  The system will confirm with a popup dialogue box that reads, "Data inserted/replaced".

## To batch load a list of costs to the database

You can import a list of costs from a TSV or CSV file into the database by using the **Import Costs** button. The file must contain all the fields appropriate to costs for that report type: vendor, start month, start year, end month, end year, name (database/item/platform/title, depending on the report type), cost_in_original_currency, original_currency, cost_in_local_currency, and cost_in_local_currency_with_tax. The fields must be named exactly in the first row of the file. Each cost must be valid to be added to the database.

Cost data should be simple numbers (avoid currency symbols and commas) with up to two decimal places, regardless of currency. Use three-letter currency abbreviations in the original_currency column, e.g., USD, CAD, EUR, JPY, GBP, AUD.

Very important: the names of the vendors and items must exactly match those values in the database or else they will be silently lost.  It is highly recommended that you always start by using Export Costs and select the checkbox to include items without cost data, to create a template tsv file to edit from, so you have those names listed for you as they appear in the database. Then edit that to add your data and the resulting file should reliably import.

There are separate files with slightly different columns for each of the 4 Master Report types.

Note that just copying/editing the TSV files in the all_data/costs folder will not add the data, as it must be "imported" in order to get added to the search database for use with Visual and Search.

### Upgrading from 1.0 to 1.1
The format of the costs tables in the search database was significantly changed from release 1.0 to 1.1. If you entered cost data in 1.0, you need to use that version to export all of your cost data, for all report types that you have cost data for. Then close the app and remove all of the cost files and folder from all_data/.DO_NOT_MODIFY/costs and then using the new app rebuild you database using the Rebuild button under Settings. If you have imported a lot of C5 SUSHI reports, this can take a long time, so don't wait for it.  Then you will need to merge your old cost data into the new format, with the date columns (see advice above about using Export Costs first) and then re-import.