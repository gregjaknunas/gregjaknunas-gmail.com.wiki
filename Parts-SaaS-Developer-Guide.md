## Overview

Parts SaaS is the latest offering from IHS Markit providing a simple RESTful web service giving access to the extensive Electronic Parts data.  The solution provides access to the parts-saas API which uses the latest web technologies for authentication, request data, and response data.  The Parts SaaS JS SDK encapsulates the calls to the API.  In order to help developers jump-start their development, the parts-saas-ui sample web application shows code examples, formatted JSON request and response objects, and grid views of meta and data responses.

This guide will identify additional documentation and resources needed for development of applications utilizing the parts-saas API.

1. Parts SaaS SDK + Reference UI
2. Authentication and Authorization
3. Parts Search

## Parts SaaS SDK + Reference UI
The Parts SaaS SDK allows developers to quickly integration the Parts SaaS solution into their Javascript application.  The SDK library is included in the Reference UI.  The quickest and easiest way to get familiar with the Parts SaaS SDK is to start with the reference UI.

### Download Reference UI + node.js
IHS Markit will provide parts-saas-ui.zip containing the source code for the Reference UI.  node.js is needed in order to build and serve the Reference UI.  That can be downloaded here:
[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

### README.md
View README.md for information on building the Reference UI and integrating the SDK into your application.

### Parts SaaS SDK
A copy of the Parts SaaS SDK is bundled within the Reference UI.  It can be found here:
parts-saas-ui/src/app/libs/ihsm-parts-sdk.min.js

### Hosted Reference UI
IHS Markit provides a hosted copy of the Reference UI to demonstrate the capabilities of the Parts SaaS solution:
[https://4donlinetest.ihs.com/parts-saas-ui/#/login](https://4donlinetest.ihs.com/parts-saas-ui/#/login)

### Build and Serve Locally
Open a shell window and cd to the unpacked parts-saas-ui.zip.  From there run the following commands:

* npm install
* npm start

### Open in Browser
Load the url for locally running client:

* [http://localhost:4200/#/login](http://localhost:4200/#/login)

NOTE: The local server is configured to proxy all API calls to [https://4donlinetest.ihs.com/parts-saas](https://4donlinetest.ihs.com/parts-saas)

### Login
Enter Username and Password on the login page. You will need valid credentials to access the IHS Markit Parts SaaS API.  These will be given by an IHS Markit representative.

The Parts Search page is presented after authenticating with valid credentials.


