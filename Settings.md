![Settings Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/SettingsHelp.PNG)

Aside from the folder choices, most of these settings should be left alone unless you are having a problem with a specific SUSHI vendor and they advise you that you need a different setting for one of these.
You can change these back and forth in between fetching reports if a particular vendor needs settings imcompatible with other vendors.  This is most likely to happen with User Agent.

## General

**Show Debug Messages in Console Window:** Shows the verbose debug messages in the console window of the program. Useful for finding errors, and especially for capturing the exact URLs being sent by Fetch Reports and Fetch Special Reports to a vendor's SUSHI server, in case you are getting errors from them and need to communicate with them or Project COUNTER to report problems.

## Reports

**Yearly reports directory:** Location of where to save yearly reports, reports that have the exact calendar year (in the case of current year, January through the month before when the report is run).

**Other reports directory:** Default save location for non yearly reports, including all Fetch Reports with non-calendar-year date ranges and all Fetch Special Reports. Reports saved here will not be added into the search database.

**Report request interval:** The amount of seconds to wait between requesting reports from a given vendor. 

Some vendors require us to wait multiple seconds between sending multiple report requests to their SUSHI server. 

**Request timeout:** Amount of seconds to wait before cancelling a request for reports. 

Most servers will give a prompt response, even if an error, but some may simply refuse to respond so this is when to "give up waiting" for any one vendor response.  This timeout reply will apply per individual report requested of that server.

**Concurrent Vendors:** The maximum number of vendors to work on at the same time, a high number can impact your desktop computer's performance.

**Concurrent Reports:** The maximum number of reports to work on at the same time, a high number can impact your desktop computer's performance. 

**Empty Cell:** Empty cells retrieved in reports will be replaced by whatever text is entered here. 

The COUNTER standard is to have cells without data be blank but you may have a use case for wanting something else for certain special reports. You can change this back and forth within a Tool run session for specific needs.

## Costs

**Default currency:** The currency shown first in the options in the Costs tab. This does not have to be one of the currencies in the default list.

## Save All Changes
Make sure you click this button after making any changes to the settings above it.  

Changes take effect immediately, but if you are in the middle of running a Fetch of any kind while making these changes, that Fetch run will not be affected by the changes.

## Search

**Rebuild Database:** 
Rebuilds the database from scratch based on the TSV files in the "./all_data/.DO_NOT_MODIFY/" (hidden) directory. Also rebuild the costs in the database from the files in "./all_data/costs/" directory. Here "." is the directory the program is installed in. 

If you have a lot of vendors and/or many years of data, this can take a very long time.  This will also include any data imported from COUNTER 4 or 5 reports using the Import Reports functions.