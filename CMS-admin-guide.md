This is a guide for CMS Administrators to document troubleshooting and problem-solving processes.

Use the label "CMS" on Github issues that involve admin changes or developer work on the CMS.

# CircleCI publication flow process
ODDD uses [CircleCI](https://app.circleci.com/pipelines/github/DOI-ONRR) to publish updates from dev to the live site. Here are current instructions for this publication process
* Navigate to ODDD's [CircleCI account](https://app.circleci.com/pipelines/github/DOI-ONRR).
* Use the filters to select:
    * Project: onrr.gov site
    * Branch: main


# Directus pagination issues
* Directus has a feature where it creates pagination in pages where there are many instances of content/card/tab/accordion blocks. This feature removes all the manual organizing we do within a page, so we need to increase the limit of block instances allowed within a page.
* In order to increase the number of instances that can be on a page, within the CMS go to:
   * Settings gear (on the left-side panel)
   * Data model
   * The correct data model (ex: expansion panels)
   * Within the correct data model, select the Builder field (ex: expansion panel blocks)
   * Within the Builder field, select the Interface option
   * Increase the "Per Page" option to 150
   * Click the purple checkmark at the top right to save your changes
* This fix for pagination is also cataloged in GitHub issue #[2052](https://github.com/ONRR/onrr.gov-site/issues/2052)