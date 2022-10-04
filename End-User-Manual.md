# How to use the pipeline?

On a regular basis (e.g. weekly), at a cadence specified by PAWS, the data pipeline runs a refresh of all the automated data sources (ShelterLuv,  Salesforce). Every time it runs, matches will be re-assessed and foster data updated. In order to update volunteer data as well, the volunteer data needs to be manually exported from Volgistics and uploaded into the data pipeline prior to its next run. 

# Where to access the pipeline? 

Log in to the pipeline here: https://test.pawsdp.org/

# How to log in?

New users are created through a PAWS admin user (contact PAWS staff). If an existing user needs to reset their password, they can do so via the "Forgot password?" option on the login screen. 

# How to update data?

## Volgistics: 

- Log in to Volgistics, go to Print -> Table Style Reports -> Excel Spreadsheet -> "All volunteer information (stock)"
- When the report is done, an email will appear in the Volgistics Mailbox with the subject "All volunteer information (stock)"; clicking on this message will save the excel file to your computer
- Go to the pipeline website, log in as admin, go to "Admin" tab, select the volgistics file from your Downloads, and click Upload
- Upload can take a few minutes; when the upload is done, there is no immediate feedback; navigate to a different tab and then back to the Admin tab to see if the "Last Updated" date was refreshed

## Salesforce:

### Contacts 

- Go to [report in salesforce](https://phillypaws.lightning.force.com/lightning/r/Report/00O3p0000061LOEEA2/view?queryScope=userFolders)
- Click on the filter icon, and select "Last Modified Date" and specify the time interval since the last report 
- Select "Export" and "Details Only", and xlsx format
- Rename the file 'Paws_Account_and_Contact_Data_12_01_2021_TO_06_17_2022' (replacing the dates as needed)

### Donations

- Go to [this report](https://phillypaws.lightning.force.com/lightning/r/Report/00O3p0000061GJnEAM/view?queryScope=userFolders)
- Click on the filter icon, and select "Close Date" and specify the time interval since the last report 
- Select "Export" and "Details Only", and xlsx format
- Rename the file 'Salesforce_PAWS_Donation_11_16_2021_TO_12_02_2021' (replacing the dates as needed)

## Shelterluv:

No need to upload; system will connect to Shelterluv automatically

# How to trigger matching? 

Press "Run new analysis"

# How to trigger new RFM scoring?


