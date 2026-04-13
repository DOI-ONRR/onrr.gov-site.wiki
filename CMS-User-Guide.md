# Introduction

The [Content Management System](CMS) is where we update content for the new onrr.gov website. The CMS is built with [Directus](https://directus.io/), meaning that the [user interface](https://docs.directus.io/app/overview/) is a no-code presentation layer for data and content. The purpose of this users guide is to help everyone tasked with updating/modifying the new onrr.gov site navigate through the new CMS user interface.

# Table of Contents
  * [Building a new webpage](#Building-a-new-webpage)
  * [Setting up tabs](#Setting-up-tabs)
  * [Setting up accordions](#Setting-up-accordions)
  * [Setting up cards](#Setting-up-cards)
  * [Adjusting content dimensions](#Adjusting-content-dimensions)
  * [Adding images and proper tagging](#adding-images-and-proper-tagging)
  * [Adjusting images](#Adjusting-images)
  * [Creating tables](#Creating-tables)
  * [Adding external links](#Adding-external-links)
  * [Adding internal links](#Adding-internal-links)
  * [Adding button links](#Adding-button-links)
  * [Adding documents and proper tagging](#Adding-documents-and-proper-tagging)
  * [Linking to PDFs and other documents](#Linking-to-PDFs-and-other-documents)
  * [Updating and archiving documents](#Updating-and-archiving-documents)
  * [Updating collections](#Updating-collections)
  * [Updating events collection](#Updating-events-collection)
  * [Updating press release collection](#Updating-press-release-collection)
  * [Updating pricing collections](#Updating-pricing-collections)
      * [Indian Gas Major Portion Pricing](#Indian-Gas-Major-Portion-Pricing)
      * [Indian Gas Index Zone Pricing](#Indian-Gas-Index-Zone-Pricing)
      * [Indian Oil Index-Based Major Portion Pricing (IBMP)](#IBMP-Pricing)
      * [NYMEX Pricing](#NYMEX-Pricing)
  * [Contacts](#Contacts)
      * [Adding a new contact in the collection](#Adding-a-new-contact-in-the-collection)
      * [Updating a contact in the collection](#Updating-a-contact-in-the-collection)
      * [Adding the contacts collection to a page](#Adding-the-contacts-collection-to-a-page)
      * [Bulk update contacts using import/export](#bulk-update-contacts-using-importexport)
  * [Handbooks](#Handbooks)
      * [Updating table of contents](#Updating-table-of-contacts)

# Building a new webpage

To create a new webpage:
1. Navigate to the Content section and click on Pages
2. Click the ‘Plus’ button on the top right of the Pages display

![Image of the main CMS page, with the Pages location and Plus button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/webpage_1.png)

3. Clicking the ‘Plus’ button will open a new ‘Creating Item in Pages’ display, as shown below: 

![Image of the ‘Creating Item in Pages’ display, showing the sections described in Step 4 below](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/webpage_2.png)

4. Fill out the following information:
    - Set the Status to "Published"
        - Note: this might change soon
    - Set an appropriate webpage title
    - Set the slug to what you want to url title to be
        - Example: the Public Affairs webpage slug is set to “public-affairs”
    - The url sequence is automatically filled in when you set the Parent webpage location 
    - Select the Hero Image by clicking the 3 grey dots on the top right of the Hero Image box
        - Each main category (Getting Started, Reporting, References, Paying, Compliance & Enforcement, Indian Resources, About ONRR) has a specific Hero Image
        - Make sure you use the correct Hero Image for where your new webpage is residing
    - Set the Parent webpage location  
        - Example: for Public Affairs, the Parent would be set to “About ONRR”
    - Keep the Template set to default
5. Once you fill out this information, be sure to click the “Check Mark” at the top right of the page.
    - If you do not click this, your new webpage will not be saved.
6. After clicking the “Check Mark”, your new page is created.
    - You can now move on to adding content within the webpage.

# Setting up tabs

To create tabs within a page:
1. Navigate to the page you want to modify
2. Scroll down to the “Page Blocks” section 
3. Decide if you need to create a new Tab Block or if you can apply an existing one
4. To add an existing tab block, click the “Add Existing” drop down and select “Tab Block”
    - Then, search for the existing tab block you want to add
    - Since all of the content will already be in the existing tab block, there is no need to add any, and your task is complete

![Image of the Page Block with "Add Existing" button clicked to show the "Add Existing Tab Block" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/tabs_1.png)

5. To create a new Tab Block, click the “Create New” drop down and select “Tab Block” as seen in the image below:  

![Image of the Page Block with "Create New" button clicked to show the "Create New Tab Block" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/tabs_2.png)

6. This will open a “Creating Item in Tab Block” window
    - Set the status to published
    - Create a tab block label 

![Image of the “Creating Item in Tab Block” window, with the Status and Lab Block Label inputs highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/tabs_3.png)

7. For each tab, you will need to first create a “Tab Block Label”
    - Add tab block labels by clicking the “Create New” dropdown and selecting “Tab Block Label”
    - The labels will appear in orange within the Tab Blocks panel

![Image of the Tab Block with "Create New" button clicked to show the "Create New Tab Block Label" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/tabs_4.png)

8. Add the content you want within a tab below the orange tab block label

![Image of a completed tab block showing the orange tab block labels with card and content blocks beneath](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/tabs_5.png)

9. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
10. Great examples of tabs and nested tabs can be found on the following CMS pages:
    - 2016 Processed Gas Example, for complex 1st and 2nd level tabs
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/68
    - Payment Options, for simple 1st level tabs
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/21

# Setting up accordions

To create expansion panels within a page:
1. Navigate to the page you want to modify
2. Scroll down to the “Page Blocks” section 
3. Decide if you need to create a new accordion or if you can apply an existing one
4. To add an existing accordion, click the “Add Existing” drop down and select “Expansion Panel”
    - Then, search for the existing expansion panel you want to add
    - Since all of the content will already be in the existing expansion panel, there is no need to add any, and your task is complete
5. To create a new accordion, click the “Create New” drop down and select “Expansion Panel” as seen in the image below:  

![Image of the Page Block with "Create New" button clicked to show the "Create New Expansion Panel" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/acc_1.png)  

6. This will open a “Creating Item in Expansion Panel” window
    - Set the status to published
    - Create a tab block label 
7. Still within the “Creating Item in Expansion Panel” window, you will first need to create an “Expansion Panel Block Label” for each accordion you want to have
    - Create a unique name for the block label. This name will display on the webpage
    - The labels will appear in orange within the Expansion Panel Blocks

![Image of a completed expansion panel block showing the orange expansion panel labels with card and content blocks beneath](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/acc_2.png)

8. Add content you want within a given accordion below the appropriate orange Expansion Panel Label
9. If the accordion needs to default to open, return to the Expansion Panel. In the Open by Default Field, click on Select an Item. From the Select Item list that opens, find and select the unique Expansion Panel Block Label you just created. Hit the check button in the upper right

![Screenshot of select item window with the select and check button highlighted](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/accordions_01.png)

10. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
11. Great examples of accordions can be found in the following CMS pages:
    - The Unbundling tab of Valuation and Pricing, for a single accordion used as a warning
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/50
    - The Indian Payor Handbook Chapters 2 and 3, for complex accordions within 2nd level tabs
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/99
    - Any of the Contacts – Troubleshooting tabs, for accordion-heavy content

# Setting up cards

To create cards within a page:
1. Navigate to the page you want to modify
2. Scroll down to the “Page Blocks” section 
3. Decide if you need to create a new card block or if you can apply an existing one
4. To add an existing card block, click the “Add Existing” drop down and select “Card Block”
    - Then, search for the existing card block you want to add
    - Since all of the content will already be in the existing card block, there is no need to add any, and your task is complete
5. To create a new card block, click the “Create New” drop down and select “Card Block” as seen in the image below:

![Image of the Page Block with "Create New" button clicked to show the "Create New Card Block" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/card_1.png)

6. This will open a “Creating Card Block” window (pictured below)
    - Set the Status to published
    - Create a Block Label 
    - Choose a Block Color
        - Secondary Blue – Contact Info
        - Yellow – Cautions and Announcements
        - Purple – Information and Contact Us/Troubleshooting
        - Primary Blue – Everything else
        - Specifically for the Homepage: Primary Blue = Nav Categories, Secondary Blue = Quick Actions, Yellow = Announcements, Purple = Documents (press releases, reporter letters), Green = NRRD
    - Decide the “Block V Col”
        - 12 for full page length
        - 6 for half page length
        - 4 for 1/3 page length
    - Decide if you want your cards to have Equal Column Height
    - Then finally, add your content   

![Image of the Card Block input items, which are listed above in Step 6](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/card_2.png)

7. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
8. Great   examples of card blocks can be found in the following CMS pages:
    - 2016 Processed Gas Example for yellow caution and purple info cards. Cards are usually length size 4 (taking up 1/3 the page) and organized on the right-hand side of the page. Equal Column Height is mostly disabled (within the detailed example) so that the card is only the size/height of the content within it.
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/68
    - The ‘How to Appeal’ and ‘Sureties’ tabs within Appeals for purple info cards of equal column heights. How to Appeal shows card lengths of 4 and 8. Sureties cards at all length 4.
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/27
    - The ‘Current’ tab within Information Collection Requests page to show purple info cards of equal card height, and also links to other ONRR webpages with each card.
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/46
    - The Oil & Gas Production – References – Training card for 2 columns within 1 card
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/19
    - When the Contacts collections are completed, these will be great example of complex compiling of cards.

# Adjusting content dimensions

1. For all page builder options (Content Block, Tab Block, Card Block, and Expansion Panel), there is the “Block V Col” input option within each Block. 
2. You can adjust this “Block V Col” in the following ways:
    - 12 = full page width
    - 8 = 2/3 page width
    - 6 = 1/2 page width
    - 4 = 1/3 page width
3. Instead of manually adjusting “Block V Col” for each Block, you can instead use the “Layout Column Block”
    - This is found under Page Blocks, within Add Existing:

![Image of the Page Block with "Add Existing" button clicked to show the "Add Existing Layout Column Block" option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/adjust_1.png)

4. Within the Layout Column Block, you have the option to set the width to 4 (1/3 page width) and 8 (2/3 page width)

![Image of the Layout Column Block, showing the width options of 8 and 4](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/adjust_2.png)

5. When you add a Layout Column Block, they act much like the orange Tab Block Labels and orange Expansion Block Labels described in sections above. 
    - You put content you want to have a specific page width under the purple Layout Column Block.
    - Content beneath the Layout Column Block should have their “Block V Col” with set to 12, as there is no need to adjust since that is the Layout Column Block function

![Image of the Layout Column Block added to the Page](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/adjust_3.png)

6. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
7. Great examples of different content dimension options can be found in the following CMS pages:
    - Compliance overview, for cards with 12 width, then content within cards as 8 width and images within cards as 4 width
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/22
    - Oil and Gas Production – References tab for cards with varying widths of 4, 6, and 8
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/19
    - Indian Resources – Assistance – FIMO tab for an example of using the Layout Column Blocks
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/23

# Adding images and proper tagging

1. Before adding an image to a page, you must first add the image to the Images File Library

![Image of the Images File Library, with the file location and Plus button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_1.png)

2. Click the “Plus” button at the top right of the Images File Library
    - This will give you the option to drag and drop your file into the library
    - You can also click the 3 vertical dots to import a file from a url

![Image of the Add File window, where you can drag and drop your file into the library](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_2.png)

3. Once your image is added to the Images File Library, click on the image and fill out the following information:
    - Title – give the image a clear title
    - Description – add the appropriate Alt Text for 508 Compliance here
    - Tags – Used to internally find/sort images or externally produce search results that leads users to their desired image via search engine indexing. When tagging images, always include tags for the breadcrumbs of the image location in addition to any helpful descriptions.
        - Tags should include spaces between words.
        - Tags should use capitalization related to the location titles or proper nouns and names.
        - Tags should use ampersand (or "&") if it is used in a breadcrumb location title or proper noun or name. Otherwise, descriptive tags should spell "and".
        - Tag example for Kimbra Davis’s director picture, tags include “About ONRR” “Organization & Leadership” “Leadership” “Director Pic” “Kimbra Davis”

![Example of the Image data needed to be filled out, as explained in Step 3 above](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_3.png)

4. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
5. Please browse the Images File Library to better familiarize yourself with proper methods of titles, alt text, and tagging
    - https://dev-onrr-cms.app.cloud.gov/admin/files/folders/8b8666f8-5267-4480-93a6-0943d6ad1277
6. Once the image and all the image’s metadata is saved within the Images File Library, you can now add it to a page
    - Navigate to your desired page and content block that you want the image added
    - Within the Block Content, click the grey “Plus” button on the left side, and click the image icon
    - Select the option to Choose File from Library
    - The Images File Library will appear, then you can search for your desired image by the image title.
    - Click the circle to the left of the image title to select it, then click the “Check Mark” button at the top right to save and add it to your page
    - Your image is now incorporated as part of your page content!

![Image of the Block Content, with the Plus button and add image icon highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_4.png)

![Image of the Upload File from Device window, with Choose File from Library highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_5.png)

![Image of the Images File Library, with the search and save functions highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_6.png)

7. Remember to click all “Check Mark” buttons at the top right of each page to save your work!

# Adjusting images

1. Once you have an image uploaded and saved on a page, there are a few options to adjust the alignment and dimensions
2. To adjust image alignment:
    - Click on the image within your page, and a grey box with 4 black dots will appear at the top right side of the image.
    - Click on this box, and you will get the option to align the image to the right, center, or left of the page

![Example image showing the alignment options](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_7.png)

3. To adjust image width and height:
    - Scroll down below the image, and there are input options to adjust the width and height
    - You have to manually decide how you want these width and height numbers to change, so it can take some guesswork to get your ideal image size

![Example image showing the Width and Heights adjustment options](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/image_8.png)

4. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
5. Great examples of different image dimension options can be found in the following CMS pages:
    - Indian Pricing – How to Value – Gas tab for images within Content Blocks with a width of 6, with left alignment
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/34
    - How Leasing Works – Lease Management tabs for images within width 2 Content Blocks, with center alignment
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/10

# Creating tables

To create tables:
1. Navigate to the page and page block where you want to add your table
2. Within the block content section:
    - click the grey “Plus” button on the left side, 
    - and then click the table icon

![Image of the Block Content, with the Plus button and add table icon highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/table_1.png)

3. Once clicking the table icon, a table format will appear
    - Click the grey plus on the right side to add columns
    - Click the grey plus at the bottom to add rows

![Image of initial table format, with the plus icons highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/table_2.png)

4. You can click the grey “4 dots” to the right of the table to:
    - Add (or remove) headings
    - Align text to left, right, or center
    - Move the location of the table within the block content
    - Delete the table entirely

![Image of the "4 dots" menu, showing heading, alignment, and moving options](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/table_3.png)

5. When hovering your cursor over the table cells, the grey “4 dots” option menu appears for both columns and rows
    - For the columns, this menu lets you add columns to the left or right of the selected column, or delete the column entirely
    - For the rows, this menu lets you add rows above or below the selected row, or delete the row entirely

![Image showing the column adding options](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/table_4.png)
![Image showing the row adding options](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/table_5.png)

6. Add content in the table cells the same way you would do in Excel
7. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
8. Here are some great examples of tables within the CMS:
    - Valuation & Pricing – Valuation Regulations tab has 5 separate tables that incorporate table headers, left alignment, and both internal and external links
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/50
    - The Statutes page has one table that incorporates table headers, left alignment, external links, and is text-heavy in the description column
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/20
    - Information Collection Requests – Discontinued tab incorporates table headers, left alignment, internal links, and is a good example of a table with a lot of rows
        - https://dev-onrr-cms.app.cloud.gov/admin/content/pages/46


# Adding external links

To add external links:
1. Navigate to the page and page block where you want to add your link
2. Within the block content section, highlight the text that you want to associate with the external hyperlink
3. Right-click on the highlighted text and an options menu will appear
4. Click on the “link” option

![Image of the options menu with the link icon highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/extlink_1.png)

5. A text box will appear for you to add the desired url

![Image of the text box where you add the url](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/extlink_2.png)

6. Once you insert the desired url, hit “enter” and they hyperlink will be incorporated into your text

![Image of the text, now with a hyperlink](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/extlink_3.png)

7. That’s it! Remember to click all “Check Mark” buttons at the top right of each page to save your work!

# Adding internal links

To add internal links:
1. Navigate to the page and page block where you want to add your link
2. Within the block content section, highlight the text that you want to associate with the external hyperlink
3. Right-click on the highlighted text and an options menu will appear
4. Click on the “link” option

![Image of the options menu with the link icon highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/intlink_1.png)

5. A text box will appear for you to add the desired breadcrumb
    - Instead of putting the full url, for internal webpages you only need to add the breadcrumbs
        - For example, to link the FRN webpage, you would simply add “/references/frns” to the url field  
    - NOTE: for tabs and accordions, you will need to add in a url that doesn’t exactly match the breadcrumb
        - For example, to pull up the following dev webpage ( https://dev-onrr-frontend.app.cloud.gov/references/valuation?tabs=pricing,indian-gas-index-zone&panel=counties-for-oklahoma-index-zones ), you would add the following to the link box: “/references/valuation?tabs=pricing,indian-gas-index-zone&panel=counties-for-oklahoma-index-zones”

![Image of the text box where you add the url](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/intlink_2.png)

6. Once you insert the desired breadcrumb, hit “enter” and they hyperlink will be incorporated into your text

![Image of the text, now with a hyperlink](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/intlink_3.png)

7. That’s it! Remember to click all “Check Mark” buttons at the top right of each page to save your work!

# Adding button links

To add button links:
1. Navigate to the page and page block where you want to add your button link
2. Within the block content section, highlight the text that you want to associate with the button link
3. With the text highlighted, an options menu will appear
4. Click on the “inline link” option
5. Once in the inline link editor, click box next to "Button:" and add the desired link into the text box

![Image of the inline like editor, with the box next to button checked and a url in the text box](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/button_1.PNG)

6. After you add the desired link in the text box, click the "Create External Link" button
7. A grey button preview will now appear at the top of the inline link editor
8. Then, click "Add" to add the button to the page and save your work in the inline link editor

![Image of the inline like editor, with the button preview](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/button_2.PNG)

9. After adding the button, you will see the grey button in your page block

![Image of the page block showing the grey button](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/button_3.PNG)

10. Save your work. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
11. In preview, dev, and the live site, the button will with the correct design formatting (blue button with white type)

![Image of the live site showing a functional button](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/button_5.PNG)

# Adding documents and proper tagging

To add PDFs, Microsoft, text, and other documents:
1. Use the file folder icon in the far left navigation to open the file library
2. Select the correct folder for your file: documents, collections, or a subfolder within those
3. Use the purple + on the upper right to add a new file:



![Screenshot of Documents section, with add new file button highlighted](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/docs_02.png)


4. In the box that opens, either drag and drop or browse for your file
5. On the next page, enter a title and tags for the document
    - Title – give the file a clear and unique title
    - Tags – Used to internally find/sort documents or externally produce search results that leads users to their desired document via search engine indexing. When tagging documents, always include tags for the breadcrumbs of the document location in addition to any helpful descriptions.
        - Tags should include spaces between words.
        - Tags should use capitalization related to the location titles or proper nouns and names.
        - Tags should use ampersand (or "&") if it is used in a breadcrumb location title or proper noun or name. Otherwise, descriptive tags should spell "and".
        - Tag example for Minerals Revenue Reporter Handbook pdf, tags include “Reporting” “Oil & Gas Revenue” “References” "prepare Report of Sales and Royalty Remittance"
    

![Image of the File window, with Title and Tags input fields highlighted](https://github.com/ONRR/research/blob/main/assets/img/CMS%20User%20Guide/docs_04.png)


7. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
8. Your document is now uploaded properly
9. You can search for and edit documents within the File Library
    - When you use the "Replace File" function, the file being replaced will be removed from the CMS and the new file will be live on the website right away. 
10. When you update an existing document PLEASE keep the same document name that's in the CMS, even if the SME submits it under a new document name. If they submit an existing doc under a new document name, PLEASE save and rename it to what's in the CMS before uploading. This will prevent future broken links if you do not update the file name in each webpage location.
  



# Linking to PDFs and other documents

Now that your document is properly uploaded and tagged, you are ready to link the document in a webpage
1. Navigate to the page you want to add your document to
2. Within the page, select the Page Block where you want the document to be linked
3. Type in the text you want to display for the document link, then highlight and right click the text
4. An option bar will appear:

![Image of the option bar with the "inline" button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_5.png)

5. Click the “Inline” button, and a window with a list of all documents will appear
    - Documents saved to that specific page should appear fist
    - You can also use the keyword search feature to find your document

![Image of the "inline" window highlighting the keyword search](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_6.png)

6. Find the document you want to add, then click on the document name
    - The document will be listed above the “Inline” label and search options
7. Once you see your document selected, click the “Add” button

![Image showing the document selected within the "inline" window, with the Add button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_7.png)

8. Once the Add button is clicked, the document is now linked in the Block Content

![Image of the linked document within the Content Block](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_8.png)

10. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
9. **To add multiple documents as a list**: instead of typing out the text you want to display for the document link, just do a space then highlight and right click that space like in Step 3
10. Open the “Inline” option again and make the following selections:
    - Label = Replace
    - Type = List
11. Once you update the Label and Type selection options, search for the documents you want to list
12. Click on the documents one at a time, and you should see them listed like in Step 6 above
13. Once you have all documents listed, click Add

![Image of the "inline" window with the Label and Type options highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_9.png)

14. You should then see the documents links as a list in your Content Block
    - The document links will have the same name as the document file name

![Image of the completed documents link list in the Content Block](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/docs_10.png)

15. Remember to click all “Check Mark” buttons at the top right of each page to save your work!
16. Troubleshooting Note: If you see multiple “PDF” icons on the dev site, it means you added and improperly deleted the linked document multiple times. To fix this, you will have to delete the entire line of text (or list) and start over. It is a frustrating bug that will hopefully get fixed.

# Updating and archiving documents

## Updating documents

Many documents on onrr.gov are updated on a regularly basis. We have documents that are updated monthly, quarterly, and annually.

For documents that need to be replaced with an updated version of the same document:
1. Navigate to the "Documents" folder within the File Library of the CMS.
2. Find the document you need to update by using the search.
3. Click the purple "Replace File" button.
4. Upload the updated file.
5. Make sure the title stays the same (sometimes an update can change the title)
6. Add notes about your update in the Description box.

NOTE: You can update images in this exact same way.

![Image of the replace file function within the Documents folder of the CMS](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/DocUpdate_1.PNG)

## Archiving documents

Sometimes we get SME requests to completely remove a document from the website.

To remove a document:
1. Navigate to the "Documents" folder within the File Library of the CMS.
2. Find the document you need to remove by using the search.
3. Drag that document to the "Archive - Documents" folder that is nested within the "Documents" folder.
4. Add a note within the Description box on why it's being archived.
5. Remember to remove any instance of the document link within webpages.

NOTE: You can archive images in this exact same way.

![Image of the archive file function within the Documents folder of the CMS](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/DocUpdate_2.PNG)

# Updating collections
Note: this is a general description of how to update a collection; while the images show a specific collection, this is generally applicable to all collections.
1. Review the document (PDF or Excel) to ensure it is 508 compliant and that the document reflects the correct format, using previous formats as guidance.
2. Navigate to the collection that you will update in the Content panel. 

![image](https://user-images.githubusercontent.com/122935097/231872621-bd1961db-b429-4a71-aa5b-6493accf1406.png)

3. Click on the purple "Plus" button in the top right corner to add the new file.

![image](https://user-images.githubusercontent.com/122935097/231873123-7abd2d6a-8e04-4239-8c88-752b17bd1477.png)

4. Clicking the "Plus" button will open a new display. 
5. In this display there are several fields to fill out:
      * Under “Status”, select “Published”
      * Under “Spreadsheet” or "File", upload the document that you want to add.
      * Review the details, such as the title, date, etc. to ensure they are correct. 
      * Click on the purple "check" button on the top right corner to save the addition.

![image](https://user-images.githubusercontent.com/122935097/231873478-1470fd8c-cec1-42e8-b924-7dddb7d936a0.png)

6. After the update is saved, at the top of the list in this collection, you should see the file that you just uploaded.
      * If the file you just uploaded is located somewhere else in the collection list, you should use the two gray parallel lines to the left of the file name to drag it to the top of the list.

![image](https://user-images.githubusercontent.com/122935097/231874186-79cef356-d7ea-4e8a-a311-b275637bfc6c.png)

7. Review all of the files to ensure they are in the correct order (with the file you uploaded recently at the top). If any files are out of order, reorder them in the list.
8. Go to the page that holds the collection on the Dev site and check that the content has been updated with the file you uploaded. Send this link to the SME for review.
9. After the SME reviews the changes and approves, select the updated collection entry by checking the box to the left of its name, and then expanding the flow tool on the right panel and clicking the Publish button.

# Updating events collection
## How to Add a New Event in the ONRR CMS
Beginner Step-by-Step Guide
This guide walks you through creating an event in the Preview CMS, reviewing it, and publishing it to Dev and Live

### Phase 1: Create the Event in the Preview CMS

Step 1: Log in to the Preview CMS
* Open the Preview CMS login page and enter your username and password.

Step 2: Open the Events Collection
1. Locate the left-hand menu.
2. Click **Events** (this is called a collection — it stores all events).

Step 3: Create a New Event
1. Click the blue **+ (plus)** button in the top-right corner.
2. This opens a blank event form.

Step 4: Complete the Event Form
* Use your Word document to copy and paste content into the correct fields.

**Required Fields**

**Status**
- Change from Draft to Published

**Published On**
- Select today’s date

**Event Start Date & Time**
- Choose the event start date
- Set the time to 01:00

**Event End Date & Time**
- Choose the event end date
- Set the time to 23:00

**Content Fields**

- Time
- Title
- Location
- Description
- Who Should Attend
- Other Information
- Contact
- Email
Important

**Is Training**
- DO NOT check this box

If checked, the event will appear under Training instead of Events.

Step 5: Save the Event

Click the blue checkmark button in the top-right corner.

### Phase 2: Review in Preview

Step 6: Confirm the Event Appears

1. Return to the Events list.
2. Confirm your event appears.
3. Drag into correct date order if needed.

Step 7: Review on the Preview Website

Check:
- Spelling
- Formatting
- Dates and times
- Layout

Make edits in the CMS if needed and refresh the Preview site.

### Phase 3: Push to Dev

Step 8: Publish to Dev

1. Select the event in the Preview CMS.
2. Click the gray checkmark next to the event date.
3. Open the **Flow** dropdown.
4. Select **Publish Events**.

Step 9: Log in to the Dev CMS
* Sign in to the Dev CMS.

Step 10: Confirm Event in Dev
* Open the Events collection and confirm the event appears.
Step 11: Review on the Dev Website
* Confirm everything displays correctly.

### Phase 4: Push to Live
Step 12: Publish to Live
* Repeat the Flow → Publish Events process.
Step 13: Review the Live Website
*Confirm everything looks correct.
If Changes Are Needed
* Log in to the Production CMS, edit the event, and save changes.

Final Checklist
- Status is Published
- “Is Training” is unchecked
- Dates and times are correct
- Event order is correct
- Content matches source document
- Displays correctly in Preview, Dev, and Live

# Updating press release collection

1.  Navigate to the press release collection

2.  Click on the “Plus” to add a new item as shown below.

![Image of the Press Release Collection in the CMS](https://raw.githubusercontent.com/DOI-ONRR/research/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Press_release_collection.png)

3.  Clicking the “Plus” button will open a new “Creating Item in Press Releases” display, as shown below:

![Image of creating a new item in press release collection in the CMS](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Creating_item_in_press_releases.png?raw=true)

4.  In this display there are several fields to fill out
 * Under “Status” select “Published”
 * Under “Title” copy and paste the title from the press release document
 * Under “Date” add the date from the press release document
 * Under “File” select “Upload File from Device” and upload the press release document.

![Image of uploading a new file in press release collection in the CMS](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Upload_file.png?raw=true)

5.  Under “Excerpt” copy and paste the first paragraph from the press release document.

6.  This is what a completed entry looks like once you’ve added all information.

![Image of a completed press release entry in press release collection in the CMS](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Filled_press_release.png?raw=true)

7.  Remember to click all “Check Mark” buttons at the top right to save your work!

8.  Go to the main press release collection page in the CMS and verify that your new press release appears at the top of the page. Click on the left-hand menu at the top to view the order. Drag your press release to the top of the page if it isn’t already there.

![Image of the press release collection after adding a new press release in the CMS](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Press_release_collection_2.png?raw=true)

9.  Verify that the press release appears in dev at the top of the press release collection on the [public affairs page](https://dev-onrr-frontend.app.cloud.gov/about/public-affairs) and on the [home page]( https://dev-onrr-frontend.app.cloud.gov/).

10.  Once you have verified that the press release looks correct in dev, go to the main press release collection in the CMS. Click on the check box as shown in the image below to select the press release. Then expand the “Flows” menu on the right-hand side as shown below. Click the purple “Publish” button to publish your press release to the live site.

![Image of publishing a new press release flow from the press release collection in the CMS](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Publish_press_release_flow.png?raw=true)

11.  Verify that your press release shows up properly on the live site in the [Press Release collection](https://onrr.gov/about/public-affairs) and on the [home page]( https://onrr.gov/). The images below show how the press release should appear.

![Image of the press release collection on the homepage](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Press_release_collection_homepage.png?raw=true)

![Image of the press release collection on the public affairs homepage](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Press_release_collection_public_affairs.png?raw=true)

## Adding the GOMESA press release (or disbursements press release)
1. Follow the steps in the “Adding a new press release”. Once completed follow steps 2-1 to add the rest of the relevant information to the website. 
2. Under “Pages” on the left-hand menu in the CMS, find the “Home” page and open it by clicking on the line item. Once on the “Home” page, navigate to and open the Card Block “Revenue Statistics”.

![Image showing the homepage and the revenue statistics card block in the cms](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Homepage_revenue_statistics.png?raw=true)

3. In “Revenue Statistics”, navigate to the Content Block “Homepage Statistics” and open it.
4. Update “Status” to “Published” as shown below step 6.
5. Within “Block Content” update “Fiscal year xxxx GOMESA disbursements to the year in the press release and update the disbursements amount (shown in the image below step 6). 
6. Relink “GOMESA Press Release” to the new file. Refer to the [Adding internal links](https://github.com/DOI-ONRR/onrr.gov-site/wiki/CMS-user-guide#Adding-internal-links) in the CMS user guide for help (shown in the image below step 6).

![Image showing homepage statistics card block in the cms](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Homepage_statistics_card_block.png?raw=true)

7. Remember to click all “Check Mark” buttons at the top right to save your work!
8. Verify that the information appears properly in [dev](https://dev-onrr-frontend.app.cloud.gov/).

![Image showing revenue statistics in dev](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Revenue_statistics_verification.png?raw=true)

9. Once you have verified that the information is correct in dev, go to the main “Pages” page in the CMS. Click on the check box next to “Home” as shown below to select the “Home” page. Then expand the “Flows” menu on the right-hand side as shown below. Click the purple “Publish” button to publish your information to the live site.

![Image showing revenue statistics publishing flow](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Revenue_statistics_publish_flow.png?raw=true)

10.  Verify that the information appears properly on the homepage and check the press release link to make sure it opens the file and goes to the right document.

![Image showing final revenue statistics on the homepage](https://github.com/DOI-ONRR/research/blob/0e604c75097e69d6a874616a28e5210820de5eb9/assets/img/CMS%20User%20Guide/Revenue_statistics_final_verification.png?raw=true)

# Updating pricing collections

## Indian Gas Major Portion Pricing

1.  Navigate to the Indian Gas Major Portion Pricing collection
2.  Click on the “Plus” to add a new item as shown below: 

![Image of the Indian Gas Major Portion content page, with location and Plus button highlighted](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_1.png)

3. Clicking the ‘Plus’ button will open a new ‘Creating Item in Indian Gas Major Portion’ display, as shown below:

![Image of the "Creating Item in Indian Gas Major Portion" window, showing the option fields described in Step 3](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_2.png)

4. In this display there are several fields to fill out
    - Under “Status” select “Published”
    - Under “Spreadsheet” select “Upload File from Device” and upload the month that you want to add. There is a separate spreadsheet for each month and year so there will be 12 spreadsheets to upload annually. Refer to existing spreadsheets for an example if you are asked to create these spreadsheets. The CMS will use the spreadsheet to automatically populate the Date and the Index Zones fields. 

![Image of the Upload File window](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_3.png) 

5. Remember to click all “Check Mark” buttons at the top right to save your work!
![Image of the Check Mark box](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_4.png)

6. If you navigate back into the month you uploaded you can see what a completed month looks like once you’ve uploaded your spreadsheet.

![Image of a completed month, with Status, Spreadsheet, Date, and Index Zones filled out](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_5.png)

7. Repeat steps 1-5 for each month that you are adding to the site

8. Newly uploaded files will be at the bottom of the list. Move the new files to the top of the list, so they are in chronological order going backward from the most recent month.

9. Review your changes on the preview site. If happy with, go back into the CMS and flow your changes to the dev site. If happy with the dev site, go into the dev CMS and flow to the live site. Always check the live site to make sure everything looks okay. Reach out to web management team for assistance if needed. 
![Image of a the flow box](https://github.com/DOI-ONRR/research/blob/main/assets/img/CMS%20User%20Guide/IGMP_6.png)

## Indian Gas Index Zone Pricing

1.  Navigate to the Index Zones collection
2.  Click on the “Plus” to add a new item as shown below: 

![Image of the Index Zones collection, with the plus button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/IGIZ_1.png)

3. Clicking the ‘Plus’ button will open a new ‘Creating Item in Index Zones’ display, as shown below:

![Image of the "Creating Item in Index Zones" display, with the status and spreadsheet inputs highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/IGIZ_2.png)

4. In this display there are several fields to fill out
    - Under “Status” select “Published”
    - Under "Date" select the first of the month for the month you are uploading
    - Under “Spreadsheet” select “Upload File from Device” and upload the month that you want to add. There is a separate spreadsheet for each month and year so there will be 12 spreadsheets to upload annually. Refer to existing spreadsheets for an example if you are asked to create these spreadsheets. 
    - Once the spreadsheet is uploaded, click the “Check Mark” at the top of the page, and all data should auto-populate
5.  Remember to click all “Check Mark” buttons at the top right to save your work!
6.  Repeat steps 1-5 for each month that you are adding to the site. 
7.  Newly uploaded files will be at the bottom of the list. Move the new files to the top of the list, so they are in chronological order going backward from the most recent month.

## IBMP Pricing

1.  Navigate to the IBMP collection
2.  Click on the “Plus” to add a new item as shown below: 

![Image of the IBMP collection, with the plus button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/IBMP_1.png)


3. Clicking the ‘Plus’ button will open a new ‘Creating Item in IBMP’ display, as shown below:

![Image of the "Creating Item in IBMP" display, with the status and spreadsheet inputs highlighted](![IBMP Screenshot](https://raw.githubusercontent.com/DOI-ONRR/research/main/assets/img/CMS%20User%20Guide/IBMP_2.png)


4. In this display there are several fields to fill out
    - Under “Status” select “Published”
    - Under “Spreadsheet” select “Upload File from Device” and upload the month that you want to add. There is a separate spreadsheet for each month and year so there will be 12 spreadsheets to upload annually. Refer to existing spreadsheets for an example if you are asked to create these spreadsheets. 
    - Once the spreadsheet is uploaded, click the “Check Mark” at the top of the page, and all data should auto-populate
5.  Remember to click all “Check Mark” buttons at the top right to save your work!
6.  Repeat steps 1-5 for each month that you are adding to the site.
7.  Newly uploaded files will be at the bottom of the list. Move the new files to the top of the list, so they are in chronological order going backward from the most recent month.
Note: if you need to update any of the prices, you will need to enter the data points manually or delete the month(s) that need to be updated and then go through steps 1-5 for each month you need to update.  

## NYMEX Pricing

1.  Navigate to the NYMEX collection
2.  Click on the “Plus” to add a new item as shown below:

![Image of the NYMEX collection, with the plus button highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/NYMEX_1.png)

3. Clicking the ‘Plus’ button will open a new ‘Creating Item in NYMEX’ display, as shown below:

![Image of the "Creating Item in NYMEX" display, with the status and spreadsheet inputs highlighted](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/NYMEX_2.png)

4. In this display there are several fields to fill out
    - Under “Status” select “Published”
    - Under “Spreadsheet” select “Upload File from Device” and upload the month that you want to add. There is a separate spreadsheet for each month and year so there will be 12 spreadsheets to upload annually. Refer to existing spreadsheets for an example if you are asked to create these spreadsheets. 
    - Once the spreadsheet is uploaded, click the “Check Mark” at the top of the page, and all data should auto-populate
5.  Remember to click all “Check Mark” buttons at the top right to save your work!
6.  Repeat steps 1-5 for each month that you are adding to the site. 
7.  Newly uploaded files will be at the bottom of the list. Move the new files to the top of the list, so they are in chronological order going backward from the most recent month.

# Contacts
## Adding a new contact in the collection
Adding new contacts should only be done by the ODDD team.

For Github issues that involve updating contacts, use the "Contact Info" label.

1. Navigate to the Contacts collection
2. Click on the “Plus” to add a new item as shown below: 
![Image of the main CMS page, with the Contacts location and Plus button highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_ContactsCollection.png) 
3. Clicking the ‘Plus’ button will open a new ‘Creating Item in Contacts’ display, as shown below:
![Image of the ‘Creating Item in Contacts’ display, showing the sections described in Step 4 below.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_NewContact.png)   

4. Fill out fields for the contact group:
* **Status (required):** select “Published”
* **Page (required)/Tab/Accordion:** Type in the topics the contact is for. Page is required, tab and accordion are optional.
    Example: Page: Indian Services, Tab: Federal Indian Minerals Office (FIMO), Accordion: FIMO Headquarters Contacts

> Acceptable values:
> * Getting Started
> * System Access
> * Leases & Agreements
> * Oil & Gas Production
>   * Onshore
>   * Offshore
> * Oil & Gas Royalty
> * Oil & Gas Rent
> * Solid Minerals
> * Geothermal
> * Payments
>   * Federal accounts receivable
>   * Indian accounts receivable
>   * Debt collection
>   * Other
> * Contact Info Updates
> * Valuation & Pricing
> * Compliance & Enforcement
>   * Compliance
>   * Enforcement & Litigation Support
>   * Appeals & Sureties
>   * Cooperative Agreements
> * Indian Services
>   * Regional IIMO Contacts
>   * Federal Indian Minerals Office (FIMO)
>     * FIMO Headquarters Contacts
>     * Albequerque, NM
>     * Crownpoint, NM
>     * Farmington, NM
>     * Gallup, NM
>     * Ignacio, CO
>     * Shiprock, NM
>     * Window Rock, AZ
>     * Window Rock, NM
>   * Indian Energy Service Center (IESC)
>   * Tribal Contacts
> * Information requests
> * Website Feedback

* **Company Yn:** Check “enabled” if the contact is associated to a company and should be included on the Contacts by Company page.
* **Letter:** If the contact is associated to a company, indicate the letter it should be associated with on the A-Z navigation.
* **Header (required):** Type in the value for the header bar for the group of contacts. In the example below, it would be “Alaska”.
![Image of a contact group showing a header and three contact cards.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_ContactGroup.png) 
* **Company Name:** If the contact is for a specific company, type in the company name. If the contact is for companies that start with a letter, type in “Companies starting with: A-C”. This will be used for the Contact by Company page.
* **Operator Number:** If the contact is for a specific company, type in the operator number. This will be appended to the header, if present. Currently only used for offshore production contacts.
* **Agency:** For Indian contacts that are with other agencies, type in the agency. This will be appended to the header, if present. Currently only used for FIMO and IESC contacts.

5. Fill out fields for each individual contact you want to add (up to 6 for each group).
![Image of the primary contact section in ‘Creating Item in Contacts’ display, showing the sections described in the bulleted steps below.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_IndividualContact.png)  

* **Primary Contact/Contact 2/Contact 3/Contact 4/Contact 5/Contact 6:** The name of the contact you are adding or the group name for group email boxes. You can also add a title after a comma, if that is necessary.
* **Primary Role/Role 2/Role 3/Role 4/Role 5/Role 6:** The role of the contact. Acceptable values: Primary Contact, Back-up Contact, Supervisor, Manager
* **Email:** The email address of the contact.
* **Phone:** The phone number of the contact.
* **Fax:** The fax number of the contact.

6. Remember to click all “Check Mark” buttons at the top right to save your work!

## Updating a contact in the collection
1. Navigate to the Contacts collection.

![Image of Content menu with Contacts selected.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_ContactNavigation.png)   

2. Use the search field to find the contact you want to edit.
![Image of the main CMS page, with the Contacts location and search field highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_ContactSearch.png) 

3. Click on the contact line you want to open to edit it. See section about [adding a contact](#Adding-a-new-contact-in-the-collection) for details on the fields.
![Image of the ‘Editing Item in Contacts’ display, the name that was searched in the previous image is highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_EditContact.png) 

4. Remember to click all “Check Mark” buttons at the top right to save your work!

## Adding the contacts collection to a page
1. Navigate to the page and page block where you want to add your table.
2. Within the block content section:
* click the grey “Plus” button on the left side, 
* and then click the collections icon.
![Image of the content block icon bar with the collections icon highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_CollectionIcon.png) 
* Select the Contacts collection.

![Image of the collection field open in the content block. Contacts is being selected.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_SelectCollection.png)  
* Select the page (required), tab (optional), and accordion (optional) for the contacts you want to display on the page.
![Image of the Contacts collection category selections. Page selected is Indian Services, Tab selected is Federal Indian Minerals Office (FIMO), Accordion selected is Albequerque, NM, and Status selected is Published.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/Contacts_CollectionCategories.png)  
3. Remember to click all “Check Mark” buttons at the top right to save your work!

# Bulk update contacts using import/export

There are 4 contact groups that DISC requests ODDD to update: Royalty, Offshore Production, Onshore Production, and Leases & Agreements. These contacts are kept in the following [spreadsheet (limited access)]( https://doimspp.sharepoint.com/:x:/r/sites/NRRD/_layouts/15/Doc.aspx?sourcedoc=%7BFE85082C-23BF-4AA8-8CD0-C716C3D4A48B%7D&file=Contacts%20Spreadsheet%20-%20To%20Update.xlsx&action=default&mobileredirect=true). Sometimes these contact groups have major updates and it is easier for ODDD to make these updates as a bulk upload. Here’s how to bulk update contacts:

1. Copy the correct tab on the following [DISC spreadsheet (limited access)]( https://doimspp.sharepoint.com/:x:/r/sites/NRRD/_layouts/15/Doc.aspx?sourcedoc=%7BFE85082C-23BF-4AA8-8CD0-C716C3D4A48B%7D&file=Contacts%20Spreadsheet%20-%20To%20Update.xlsx&action=default&mobileredirect=true) into a new, separate Excel and **save it as a CSV**.
2. Within the contacts collection in the CMS, search for the appropriate keyword. 
  * For example, if you are updating Onshore Production contacts, search for onshore. 
  * Since we have around 600 contacts, be patient with the collection loading. 
![Image of the contacts collection with contacts filtered to the "onshore" keyword.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact1.png)
3. Once the search has loaded and only showing results for your keyword, check to make sure the number of contacts listed in the CMS results match the contacts listed in your CSV file.
  * If the numbers do not match, check both the CMS and your CSV to understand why. 
  * In the CMS, there might be contacts with draft or archived status that might need to be deleted.
  * In the CSV, you can double check with DISC to see if additional contacts have been added or if some have been removed. DISC usually highlights the cells that they have changed. 
![Image of the contacts collection with contacts filtered to the "onshore" keyword and the item count highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact2.png)
4. Once you have the contact count reconciled, delete the old contacts in the CMS. 
  * To bulk delete, click the box to the left of “Date Uploaded” and then click the trash can icon to the right of the search
![Image of the contacts collection with the bulk update box and delete button highlighted.](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact3.png)
  * You will then get a confirmation window. When you are 100% sure you want to delete, press the red delete button. 
![Image of the delete confirmation window](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact4.png)
5. Next, import your CSV.
  * Click the expand arrow on the Import/Export option in the right-hand menu. 
  * Drag and drop your file into the Import bar and then click “Start Import”.
  * The CSV contacts will be imported into the CMS.

![Image of the import/export option](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact5.png)

6. All the new imports are in draft status. To bulk update the statuses to Published:
  * Click the box to the left of “Date Uploaded” and then click the pencil icon to the right of the search.
  * In the batch edit box, click the check box next to Status and set the status to Published. 
  * Click the purple check button to save your work. 
![Image of the batch edit window](https://github.com/ONRR/research/blob/master/assets/img/CMS%20User%20Guide/bulkcontact6.png)
7. Check the dev site to make sure your updates are displayed.
8. Send the dev site to the SME for approval.
9. Once the SME approves, you can either use the Publish Flow function or trigger the CircleCi pipeline for onrr.gov main to update the live site. If there are hundreds of updates made, triggering CircleCi is usually more efficient. 
10. Check the live site before letting the SME know changes are live.


# Handbooks
## Updating table of contents
The table of contents for each handbook pulls from the complete pdf of the handbook. When changes are made to the handbook content, check to see if the page numbers or references have changed. If they have changed follow the steps below to update.
1. Navigate to the handbook that has been changed under the handbooks collection.
2. Click on the "Import/Export" button on the right hand side and export all items as a csv file. 
3. Open up the downloaded file and update information as needed. Save the file. Do not change any of the column names. Ignore cells that have been formatted as dates instead of page numbers.
4. Click on "Import/Export" button on the right hand side and import the file. It will update the table of contents for the handbook. 
5. Review your changes in dev and ask your SME to review as well. Once approved, check all items and then select the "Flow" button on the right hand side. Clicking on the "Flow" button will reveal a "Publish" button. Click "Publish" and your changes will be released to the live site. 
6. Confirm live site has updated properly. 