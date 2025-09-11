---
title: List contractor payment details
excerpt: >
  Get payment details for contractors in a company. This endpoint returns a list
  of all contractors 

  associated with the specified company, including their payment methods and
  bank account details 

  if they are paid via direct deposit.


  For contractors paid by direct deposit, the response includes their bank
  account information 

  with sensitive data masked for security. The payment details also include
  information about 

  how their payments are split if they have multiple bank accounts configured.


  For contractors paid by check, only the basic payment method information is
  returned.


  ### Response Details

  - For direct deposit contractors:
    - Bank account details (masked)
    - Payment splits configuration
    - Routing numbers
    - Account types
  - For check payments:
    - Basic payment method designation

  ### Common Use Cases

  - Fetching contractor payment information for payroll processing

  - Verifying contractor payment methods

  - Reviewing payment split configurations


  `encrypted_account_number` is available only with the additional scope
  `contractor_payment_methods:read:account_numbers`.


  scope: `contractor_payment_methods:read`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: get-v1-companies-company_id-contractors-payment_details
hidden: false
---