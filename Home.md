# Short title

Creating an insurance quote application using Appsody

# Author

* Gregory Dritschler <gregd@us.ibm.com>

# URLs

### Github repo

* https://github.com/IBM/appsody-sample-quote-app

# Summary

In this code pattern, we will show how to create a sample insurance quote application using Appsody.

# Technologies

* Node.js
* Java
* Spring

# Description

Appsody is an open source project that provides the following tools you can use to build cloud-native applications:

* a command-line interface to develop containerized applications, test them locally, and then build and deploy them to Kubernetes

* a set of pre-configured "stacks" and templates for popular open source runtimes (such as Node.js and Spring Boot) on which to build applications

When you have completed this code pattern, you will understand how to

* create a frontend web application and a backend REST application using the Appsody Node.js Express and Spring Boot stacks
* test the applications locally in a containerized environment
* deploy the applications to the IBM Cloud Kubernetes Service

# Flow

[[https://github.com/IBM/appsody-sample-quote-app/blob/master/doc/source/images/architecture.png]]

1. The user enters the URL of the frontend application into a browser.  The frontend application displays an insurance quote form in response.
2. The user fills in the form and clicks a button to submit it.  The frontend application validates the form data and sends a REST request to the backend application.
3. The backend application uses the [Dacadoo Health Score API](https://info.dacadoo.com/) to compute a health score from the form data and then computes a quote from that.

# Instructions

Find the detailed steps for this pattern in the readme file. The steps will show you how to:

1. Create the frontend application and run it locally
2. Create the backend application and run it locally
3. Deploy the backend application to the IBM Cloud
4. Deploy the frontend application to the IBM Cloud

# Components and services

* IBM Cloud
