# Introduction

This page is for documenting technical solutions or tips to technical issues related to cloud.gov, databases, CMS, etc. 

# Table of Contents
  * [Restaging application updates](#Restaging-application-updates)
  * [Passwords](#Passwords)
    * [Hasura password access](#Hasura)
    * [Cloud gov service account](#Service-account)
  * [Updating CMS](#Updating-CMS)

# Restaging application updates 

Cloud.gov frequently updates the programming language buildpacks available to customers. Buildpack updates include programming language updates and often include security fixes. Cloud.gov will send an email notification when applications need to be restaged with the subject line of  "Action required: restage your application".

A rolling restage operation is the quickest way to upgrade without incurring downtime. You may still want to leverage your deployment infrastructure to perform the upgrade if you have compliance requirements for redeployment operations.

You can restage your applications by opening the command line and entering
the following commands:

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling dev-nrrd

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling dev-blog-nrrd

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling preview-data

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling dev-onrr-frontend

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling dev-onrr-cms

  cf target -o doi-onrr -s dev ; cf restage --strategy rolling preview-onrr-frontend

# Passwords

# Updating CMS

Follow the instructions below in Circle Ci to trigger the CMS to update, this will need to be done with a new plugin or feature is added to the CMS. 

1. In CircleCIi, select the dev branch and click on trigger pipeline
2. Click add parameters
3. Select "boolean" for Parameter Type, in the "Name" write the command "run_cms_updates", for value select "True"

![image](https://user-images.githubusercontent.com/40175688/207657547-bac07076-df63-4725-ab80-20b6ae08a309.png)
![image](https://user-images.githubusercontent.com/40175688/207657581-73c02ed3-5fca-40ec-a1fa-d98c59010fa7.png)



