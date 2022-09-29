These are instructions for the new workflow needed to release changes to production in our new Content Management System (CMS). 

For more information about how to modify content in the CMS, please view our [CMS user guide](https://github.com/ONRR/onrr.gov-site/wiki/CMS-User-Guide).

## Preview Site

### When you receive a GitHub issue (or other task) that requires you to change content within the CMS:
* First, navigate to the correct CMS page.
* Once on the correct CMS page, make sure to UNCLICK the "reviewed" box under the Production section.

![Screen capture of the reviewed box unclicked on a CMS page.](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Preview_1.PNG)

* Make whatever content changes are needed within the CMS page.
* Be sure to click the purple check button at the top right of the CMS page to save your changes.

### After you save the CMS page:
* Check to make sure your changes are on the preview site: https://preview-onrr-frontend.app.cloud.gov/
* At this point, your changes should ONLY be available on the preview site. (That is the purpose of UNCLICKING the "reviewed" box in the CMS.)
* Check the Development Site: https://dev-onrr-frontend.app.cloud.gov/
* In the Development Site, you should see this "Draft" display below:

![Screen capture of the "Draft" display on the dev site.](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Preview_2.PNG)

### SME review
* If your task requires SME review and approval, send them the appropriate Preview Site link.
* Once you get SME approval, you can move your changes to the Development Site.

## Development Site

### In order to move your Preview Site changes to the Development Site:
* Navigate to the correct CMS page.
* CLICK the "reviewed" box under the Production section.
* Then click the purple check button at the top right of the CMS page to save your changes.

![Screen capture of the CMS page with the "reviewed" box clicked.](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Dev_1.PNG)

### After you save the CMS page:
* Check the Development Site: https://dev-onrr-frontend.app.cloud.gov/
* You should now see your changes that were previously only on the Preview Site now in the Development Site.

## Production Site

### When you are ready for your changes to go live:
* Navigate to the onrr.gov-site on CircleCI: https://app.circleci.com/pipelines/github/ONRR/onrr.gov-site?branch=main
  * Make sure the project is set to "onrr.gov-site"
  * Make sure the branch is set to "main"

![Screen capture of CircleCi.](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Production_1.PNG)

* Click the "Trigger Pipeline" button.
* The following pop-up will usually appear, click the blue "Trigger Pipeline" button.

![Screen capture of CircleCi's Trigger Pipeline popup and button](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Production_2.png)

* CircleCi will then build the workflow, with your changes incorporated.
* If CircleCi fails to build your workload, click the "rerun workflow from start" button on the far right. It will usually successfully build after a few tries. 

![Screen capture of CircleCi, with the "rerun workflow from start" button highlighted.](https://github.com/ONRR/research/blob/main/assets/img/CMS%20Workflow/Production_3.PNG)

**NOTE**: Any changes that are currently in the Development Site will be pulled into Production. Be sure to only move changes to the Development Site that are ready for Production.

### After CircleCI finishes building:
* Check the Production Site: https://prod-onrr-frontend.app.cloud.gov/
* You should now see your changes that were previously on the Preview and Development Sites now on the Production Site.
* The changes should also appear on the beta site: https://beta.onrr.gov/
* Once the new site officially launches, changes should also appear on the live site: https://onrr.gov/


