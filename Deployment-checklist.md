# Deployment checklist

After deployment a manual check will be done based on [this overview](https://knaw.sharepoint.com/:x:/r/sites/TEAM-ODISSEIPortal/Gedeelde%20documenten/General/ODISSEI%20Portal%20Maintenance/Testing/ODISSEI%20Test%20Overview.xlsx?d=w735fc8589ed84ffc8e65fa2c8a540add&csf=1&web=1&e=FWsDQG). This Excel sheet consists of several tabs:
* One tab for each metadata provider, to check the general information of each subdataverse and metadata provider specific settings, such as metadata blocks and facets used.
* A tab for checking the adjustments of the User Interface.
* A tab for checking the enrichments.
* A tab for other general functionality. (Matomo, OAI-PMH, robots.txt file)

In each tab, we have the following colums:
* Column A 'What' describes what should be tested. In most cases this describes the situation how it should be.  
* Column B 'How to test' gives an indicates where and how this can be checked.  
* Column C is for 'Additional remarks'. Info that can be of use while testing.  
* Column D (and further) contains the test result. If marked green, everything is ok. If marked orange, the result is different than expected. The header of this column indicated the testing date.   

## Quick checklist for common oversights:
* Is the 'Add data' button hidden in the navigation bar?
* Is the OAI-PMH endpoint enabled?
* Is the correct robots.txt file present, and is there a correct sitemap?
* Is the Croissant metadata-export enabled?
* Should we update the codemeta.json file?
