This is a guide for CMS Administrators to document troubleshooting and problem-solving processes.

Use the label "CMS" on Github issues that involve admin changes or developer work on the CMS.

# Testing system updates

## CMS 
When we update the version of Directus, we need to make sure we test all of our custom extensions and the flows processes.
### Custom extensions
To ensure the integrity of the CMS after an upgrade, we need to test all endpoints, hooks, interfaces, and operations custom extensions.

#### Endpoint Extensions ####

##### document #####
The document endpoint extension is tested by viewing any document via the frontend at `/document/{{document-file-name}}`.

##### link-autocomplete #####

The link-autocomplete extension can be tested by adding a new "Link Autocomplete" link in the ONRR Editor. The endpoint extension is ok if the autocomplete service returns results.

* onrr-flows
* press-releases
* reporter-letters

#### Hook extensions ####
* ibmp
* index-zones
* indian-gas-major-portion
* nymex

**Interface extensions**
* onrr-editor

**Operations extensions**
* onrr-generate-uuid

## Front end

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