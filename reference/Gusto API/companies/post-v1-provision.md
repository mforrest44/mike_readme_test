---
title: Create a company
excerpt: >-
  ### Overview

  The company provisioning API provides a way to create a Gusto company as part
  of your integration. When you successfully call the API, the API does the
  following:

  * Creates a new company in Gusto.

  * Creates a new user in Gusto.

  * Makes the new user the primary payroll administrator of the new company.

  * Sends a welcome email to the new user.

  In the response, you will receive an account claim URL. Redirect the user to
  this URL to complete their account setup inside of Gusto


  > 📘 System Access Authentication

  >

  > This endpoint uses the [Bearer Auth scheme with the system-level access
  token in the HTTP Authorization
  header](https://docs.gusto.com/embedded-payroll/docs/system-access). 


  scope: `accounts:write`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: post-v1-provision
hidden: false
---