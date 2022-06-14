# DAP templates
If you have a DAP account, you can use these links to **import** our onrr.gov reports (these are not direct links to the reports). Select **DOI Agency Profile** when prompted for a profile during the import process.

## Dashboard
https://analytics.google.com/analytics/web/template?uid=D1ZqT6y5SEmpRJrSjXvrrA

## Custom reports
* ONRR.gov 1 (Page Views, Locations, Referring Pages, and Devices): https://analytics.google.com/analytics/web/template?uid=L1yyu17yTGu6pFA3nw7F1w
* ONRR.gov 2 (Landing Pages, Screen Sizes, and Browsers): https://analytics.google.com/analytics/web/template?uid=nK_KhQO2RcOUvYzIIV3BZA

## User segment
ONRR.gov Users: https://analytics.google.com/analytics/web/template?uid=MtdwOtPATmqjkiimMyNwUQ

## Requesting DAP access
DAP access request form: https://docs.google.com/forms/d/e/1FAIpQLSc002Xp2hMjH0KxzilzfKG-ei8TzHLK-uady-qQbbAZms7jNQ/viewform

# Instructions for updating the analytics page
We update the analytics page monthly.

## Users, session & page views
* Data is in the [ONRR.gov 1 report](https://analytics.google.com/analytics/web/template?uid=L1yyu17yTGu6pFA3nw7F1w), Page Views tab.  
* Chart is generated using the Page Views worksheet in [this spreadsheet (limited access)](https://doimspp.sharepoint.com/:x:/r/sites/NRRD/Shared%20Documents/General/ONRR.gov/Metrics/Analytics/Analytics.xlsx?d=w9df3a7766c624682a447768ee3cad6b8&csf=1&web=1&e=aHYyOh). 
* In the excel, add in the month's: Total Page Views, Total Sessions, and Totals Users.
* Make sure the chart in the Excel is updated to incorporate the most recent month's data.
* Take a screenshot of the chart in the excel, save the file as ONRR_gov_Users.png, and upload it to the [analytics folder](https://github.com/ONRR/research/blob/master/onnr-dot-gov-research/analytics/) in the research repo. That will update the chart on the analytics page.
* Then update the data in the markdown table on the [Analytics wiki page](https://github.com/ONRR/onrr.gov-site/wiki/Analytics).

## Monthly Dashboard Report
* Data is in the [Dashboard Report](https://analytics.google.com/analytics/web/template?uid=D1ZqT6y5SEmpRJrSjXvrrA).  
* Apply the [ONRR.gov Users Segment](https://analytics.google.com/analytics/web/template?uid=MtdwOtPATmqjkiimMyNwUQ) to the report and export it to pdf.
* Save the file as ONRR.gov_YEAR_MONTH.pdf and upload it to the appropriate Fiscal Year folder within the [analytics folder](https://github.com/ONRR/research/blob/master/onnr-dot-gov-research/analytics/) in the research repo. 
* Add a row to the markdown table.

## Landing Pages 
* Data is in the [ONRR.gov 2 report](https://analytics.google.com/analytics/web/template?uid=nK_KhQO2RcOUvYzIIV3BZA), Landing Pages tab. 
* Add the top 3 landing pages and the number of Sessions for the month to the markdown table.

## Most Viewed Pages
* Data is in the [ONRR.gov 1 report](https://analytics.google.com/analytics/web/template?uid=L1yyu17yTGu6pFA3nw7F1w), Page Views tab. 
* Add the top 3 pages and the number of page views for the month to the markdown table.

## Referrers
* Data is in the [ONRR.gov 1 report](https://analytics.google.com/analytics/web/template?uid=L1yyu17yTGu6pFA3nw7F1w), Referring Pages tab. 
* Add the top 3 referrers and the number of sessions for the month to the markdown table. 

## Devices
* Data is in the [ONRR.gov 1 report](https://analytics.google.com/analytics/web/template?uid=L1yyu17yTGu6pFA3nw7F1ww), Devices tab.  
* Add a row with the percentages for desktop, tablet, and mobile to the markdown table.

## Browsers
* Data is in the [ONRR.gov 2 report](https://analytics.google.com/analytics/web/template?uid=nK_KhQO2RcOUvYzIIV3BZA), Browsers tab. 
* Add Device Category as a Secondary Dimension (the control for this is in the table header). 
* Add any browsers over 1% to the table and bold any over 10%.


## Downloads
* This one's not in a report.  
* Add the [ONRR.gov Users Segment](https://analytics.google.com/analytics/web/template?uid=MtdwOtPATmqjkiimMyNwUQ).
* Use the left nav to go to Behavior > Events > Overview > Event Category: Download - In the top of the display table, click on Event Label. 
* Add the top three downloads to the table.

## Outbound Links
* This one's not in a report.  
* Add the [ONRR.gov Users Segment](https://analytics.google.com/analytics/web/template?uid=MtdwOtPATmqjkiimMyNwUQ). 
* Use the left nav to go to Behavior > Events > Overview > Event Category: Outbound - In the top of the display table, click on Event Action. 
* Add the top three links to the table.

## Site Searches
* Data is available from search.gov. https://search.usa.gov/login, which you have to have an account for.
* For total searches, login to search.gov and go Analytics -> set month -> generate report. 
* To get Total Unique Searches, go to Monthly Reports and select the correct month.
