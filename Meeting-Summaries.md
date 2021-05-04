

## Sep 1
* Demo for new joiners
* Added Volgistics shifts to the pipepline. showing in the UI.
* Found a bug with uploading multi-sheet xls files - fixed.
    * This caused the DB to be wrong and that is also fixed.
* user_info table is still in progress
* We decided to remove duplicates of persons in petpoint before matching. [Issue](https://github.com/CodeForPhilly/paws-data-pipeline/issues/117)
* Opened an issue to add last successful executions in the api and UI.

## Aug 18
* Main Focus is still: [360-MVP](https://github.com/CodeForPhilly/paws-data-pipeline/projects/8)
* Fixed and closed issue - [108](https://github.com/CodeForPhilly/paws-data-pipeline/issues/108)
* Volgistics shifts is added in a branch. will merge once salesforce donations is added.
    * Discussed the addition of data sources that are not part of the matching as siblings of the matching schemas based on their relation.
* Discussed the [user_info table](https://github.com/CodeForPhilly/paws-data-pipeline/issues/86) which we will work on this week.
    * This is key for most of the other issues left to finish 360 view


## Aug 11
* Added issue 111
* Discussed the importance of keeping the discrete data
    * Create a private channel \ google folder with permissions only to people who signed the contract.  
* Chris will add another issue that will use issue 111’s data and determine exactly what to show in the UI - 360 page 

## Aug 4

* Changes from the meeting are merged!
    * 360 is now populating with the data we have
    * Fixed petpoint to use person ID and it returns a list of all pet rows in the api now
* Upgrades for 360 page were discussed, Cris is creating an issue:
    * Add salesforcedonations (data source missing)
        * Show a summary and a list
    * Add volunteers hours (data source missing)
        * We have summary, add list
    * Show summary of pets and (what exactly do we want to show?)
        * Update summary and add list
* After Chris finishes - we will generate tasks based on those requirements for the pipeline, api and UI

