# Onrr.gov document accessibility policy:

As previously communicated by ONRR’s Deputy Director, as of September 1, 2020, electronic documents submitted for posting on onrr.gov must be accessible to employees and members of the public with disabilities. 

Not only does this policy align with our commitment to inclusion, but it’s also the [law](https://www.section508.gov/manage/laws-and-policies/). Section 508 of the Rehabilitation Act of 1973, as amended, requires that all Information and Communication Technology developed, procured, maintained, or used by federal agencies must be fully accessible to employees and members of the public with disabilities.

For any documents requested to be uploaded on onrr.gov, the Open Data, Design and Development (ODDD) team will utilize automated accessibility testing tools to validate accessibility or identify issues. It is the documents owner’s responsibility and the law to manually examine and identify issues that cannot be detected by the automated testing tools. If the document you have requested to be uploaded on onrr.gov is not accessible and does not meet the automated 508 compliance standards: 1) it will not be uploaded, and 2) you will be notified and receive an accessibility report. The report will identify the accessibility errors that must be corrected by the document owner before the  ODDD team is able to upload the document on onrr.gov. Once the document is corrected, the ODDD team will run a second accessibility report. If the report doesn’t show any errors then we will upload the document on the website.
* The ODDD team has created [list of resources and available training](https://github.com/DOI-ONRR/nrrd/wiki/Accessibility#documents) to assist with this process. 
* Limited exceptions will only be granted by the Deputy Director or his designee. Any requests for exceptions must be submitted with a valid justification and will result in a two (2) day grace period.
  If you have questions, please feel free to contact the ODDD team at [onrrweb@onrr.gov](onrrweb@onrr.gov).


# Manual accessibility testing of documents - checklist

While all documents on onrr.gov are required to pass automated accessibility testing before they are publicly available, manual accessibility testing is also required. Manual testing is the document owners’ responsibility.

This checklist is designed to outline best practices that ONRR document owners should follow when manually testing. The goal of this checklist is to ease the document owners’ burden of manual testing and ensure that manual testing methodology is uniform across the agency.

This checklist is organized by the WCAG requirement that needs testing. Each [WCAG](https://www.w3.org/WAI/WCAG21/Understanding/) requirement is linked to its explanation webpage and a brief description is included within the checklist. Take time to read each linked explanation webpage to fully understand the requirements.

For each requirement, key issues to check are listed based on document type. This is not an exhaustive list, but rather a list of commonly found issues within ONRR documents. Be sure to fully check your document for each requirement, not just the common issues listed here.

If you have any questions about manually testing ONRR documents, email [onrrweb@onrr.gov](mailto:onrrweb@onrr.gov) for additional help.

## Automated testing

For all documents, make sure it passes the document type’s automated testing. It is the content owners’ responsibility to make sure it passes before the document is made publicly available on onrr.gov.

## Non-text content [WCAG 1.1.1](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html)

All non-text content that is presented to the user has a text alternative that serves the equivalent purpose. (This is also called alt-text.)

### PDF
* Make sure non-text content that is decorative (like horizontal line separators) is properly tagged as decorative.
* Check bulleted lists to make sure they are properly tagged as lists.

### Power Point
* In the Accessibility tab located at the top navigation ribbon, you can mark shapes, images, etc. as decorative. This functionality is located within the screen reader section of the accessibility tab.

## Meaningful sequence [WCAG 1.3.2](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence)

When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined.

### PDF
* Check the reading order. Sometimes the reading order looks ok, but headers and footers can be left out in both reading order and tags pane.
* Depending on how large the document is, it can be better to manually set the reading order as sometimes the automated tagging option is not correct.

### Power Point
* Open the reading order pane. Check every slide to make sure the reading order makes sense. Sometimes document owners intentionally have a reading order which might seem out of sequence to us. If you are unsure, follow up with the document owner to make sure the reading order is how they intended.
