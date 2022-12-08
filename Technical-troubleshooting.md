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


