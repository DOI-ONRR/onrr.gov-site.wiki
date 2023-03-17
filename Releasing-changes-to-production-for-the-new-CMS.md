These are instructions for the new workflow needed to release changes to production in the Content Management System (CMS), Directus.

The workflow diagram, below, illustrates the general steps to releasing changes to production:


![CMS-ProdRelease-WorkFlow-V3](https://user-images.githubusercontent.com/122935097/225918162-c68536c8-7398-4f14-9831-b4eeaacc20a7.png)

For more information about how to modify content in the CMS, please view our [CMS user guide](https://github.com/ONRR/onrr.gov-site/wiki/CMS-User-Guide).

## Add or Change Content

### Use the CMS
A change to the CMS is identified (via GitHub request or internal innovative effort), which indicates that you must change content within the CMS, then you take the following steps:
* First, navigate to the correct CMS page or collection.
* Make content changes that are needed within the CMS page or collection.
* If the change is within a collection, navigate to the appropriate collection and click on the plus button for a new entry.

![CMS-Release-WikiUpdate-Image007](https://user-images.githubusercontent.com/122935097/225732396-92790f01-2960-4795-9095-12e156130da7.JPG)

* Click the purple check button at the top right of the CMS page, or after adding a new entry to a collection, to save your changes to the Development site or “dev site”. If you are making a change to a specific page block, you must click the purple check button at the top right for that specific page block and then again for the page that it lives under. 

![CMS-Release-WikiUpdate-Image001](https://user-images.githubusercontent.com/122935097/225448804-1bbc2405-2640-43d0-b453-b9b7b722b9f6.JPG)

* Review the page's "Status":

Status Name  | Status Purpose | Additional Comments
------------- | ------------ | ------------
Published  | Allows CMS user to make an immediate change that will appear on the dev site. | Published status will be used for typical edits and changes that meet the immediate need of issue creator or innovative effort. _Note: Published status will be used most of the time._
Unpublished  | Allows CMS user to make gradual changes to a page or page block that will not be shown on the dev site, until status is changed. | Unpublished status can negatively impact the menu bar. If a page is present on the main menu bar and is selected as Unpublished, the menu bar may disappear. If specific elements of a page block are selected as Unpublished, it should not impact the website negatively.
Archived  | Allows CMS user to store a press release within the archive tab on the website: https://onrr.gov/about/public-affairs?tabs=press-release-archive | Archive status is only used for the press releases collection. This status is used when the Public Affairs manager requests for older press release to move to the archive tab on the website. _Note: this archived status is used differently than archiving a document or image, which is discussed in the CMS wiki about [archiving a document](https://github.com/DOI-ONRR/onrr.gov-site/wiki/CMS-User-Guide#archiving-documents)._

![CMS-Release-WikiUpdate-Image005](https://user-images.githubusercontent.com/122935097/225450617-eade81a6-62cd-43c1-bfc1-aff2856661ae.JPG)


* Check the Dev site to make sure your changes are correct: https://dev-onrr-frontend.app.cloud.gov/
_Note: your changes have not been published on the live site that is publicly available._

### Request SME review Content
* If your task requires SME review and approval, send them the appropriate Dev site link.
* Once you get SME approval, you can publish your changes.

### Publish Changes to a Page in the Flow Tool
* Now that you know the page’s changes present on the Dev site are correct, in the CMS, find that page.
* Check the box on the left side that indicates that the page is selected. Note that by checking the box for the page, changes made in specific page blocks will be included.
* In the right panel, select the Flow tool and expand the drop down. Then, click the purple Publish button.

![CMS-Release-WikiUpdate-Image002](https://user-images.githubusercontent.com/122935097/225445092-0d39d502-4fcb-4ac9-87d1-8dc061b79351.JPG)
* Confirm that the changes appear on the live site: https://onrr.gov/
* If the changes appear on the live site correctly, notify the issue creator and close out the GitHub issue.

### Publish Changes to a Collection in the Flow Tool
* After you know the changes to the collection are present on the Dev site are correct, in the CMS, find the page that the collection is located.
* Check the box on the left side that indicates that the correct page is selected. Note that by checking the box for the page, changes made in specific content areas where the collection lives will be included.
* In the right panel, select the Flow tool and expand the drop down. Then, click the purple Publish button.


## Delete Document or Image
A document or image within the CMS has been identified to be deleted or to be replaced, then you should take the following steps:
* Select the document and [archive the document](https://github.com/DOI-ONRR/onrr.gov-site/wiki/CMS-User-Guide#archiving-documents).

![CMS-Release-WikiUpdate-Image006](https://user-images.githubusercontent.com/122935097/225446671-ef112524-3425-4521-82e9-2877cc274895.JPG)
* Remove the document hyperlink from any page where it is featured or linked to.

## Delete Page, Content within a Page, or Collection Entry
A page, content within a page, or an entry to a collection has been identified to be deleted. An ONRR employee submits a GitHub issue to delete a page, then you should take the following steps:
* Navigate to the specific page related to the submitted GitHub issue.
* Check the box on the left side that indicates that the page is selected.
* Select the grey trashcan icon in the top right corner.

![CMS-Release-WikiUpdate-Image003](https://user-images.githubusercontent.com/122935097/225447671-16f6980b-1a8b-4193-9584-d69dcd09dd96.JPG)

* Select the Delete button. _**Note: this action is permanent and cannot be undone; be certain that this is the correct page or page content.**_


![CMS-Release-WikiUpdate-Image004](https://user-images.githubusercontent.com/122935097/225447733-c3353f9d-41c3-412a-9727-641b3926bf28.JPG)


