---
title: Get a single payroll
excerpt: >-
  Returns a payroll. If payroll is calculated or processed, will return
  employee_compensations and totals. Results are paginated, with a maximum page
  size of 100 employee_compensations.


  Notes:

  * Hour and dollar amounts are returned as string representations of numeric
  decimals.

  * Hours are represented to the thousands place; dollar amounts are represented
  to the cent.

  * Every eligible compensation is returned for each employee. If no data has
  yet be inserted for a given field, it defaults to “0.00” (for fixed amounts)
  or “0.000” (for hours ).

  * When include parameter with benefits value is passed, employee_benefits:read
  scope is required to return benefits
    * Benefits containing PHI are only visible with the `employee_benefits:read:phi` scope

  scope: `payrolls:read`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: get-v1-companies-company_id-payrolls-payroll_id
hidden: false
---