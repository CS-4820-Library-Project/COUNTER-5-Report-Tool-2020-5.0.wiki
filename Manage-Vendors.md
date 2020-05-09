![Manage Vendors Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/ManageVendorsHelp.png)


## Manage Vendors

This page is used to add, delete or edit the vendors, or batch load many vendors. 

This list needs to include all vendors that you wish to either harvest directly using SUSHI R5, or manually import COUNTER-compliant reports for.


**Select Vendors**
This is a list of any vendors that have previously been added


**Edit Vendor**
If a vendor is selected in the list on the left. The vendor's information will be shown here. These fields correspond to all possible pieces of information that you may have for a vendor. 
Name is the only required field for a vendor.

While SUSHI R5 official rules require every compliant vendor to require a customer_id, in practice, not all do.

A few vendors require you to have a separate vendor record with different platform codes for their different platforms, e.g., Elsevier for ScienceDirect, Engineering Village, and Scopus. Other vendors have chosen to require entirely separate vendor credentials for their different platforms instead of using the platform code, such as Oxford, Taylor & Francis, and Sage, all of which require separate vendor records for their ebooks versus journals usage data (as of May 2020).

**"Non-SUSHI Vendor" checkbox** can be checked to signal that this vendor is used only for file imports and is not going to be used to fetch data from a vendor.

You can put whatever information you like in the Description and Third party provider boxes. The third party provider was intended to keep track of when the vendor is using a company like Atypon, ScholarlyIQ, LibLynx, or Sheridan PubFactory to provide their COUNTER data, as that can be helpful in knowing when monthly data will be available or for troubleshooting problems.


* Save Changes: Saves the above text fields to the selected vendor
* Undo Changes: Reloads the Vendor details that are currently saved
* Remove Vendor: Deletes the vendor from the vendor table. It does NOT delete any report data you have loaded for that vendor in the search database and json and tsv files.

* Add a new vendor opens a separate window asking the user to enter all the data they have in order to create the new vendor profile. 




