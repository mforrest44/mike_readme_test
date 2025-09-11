---
title: Prepare a payroll for update
excerpt: >-
  This endpoint will build the payroll and get it ready for making updates. This
  includes adding/removing eligible employees from the Payroll and updating the
  check_date, payroll_deadline, and payroll_status_meta dates & times.

  Results are paginated, with a maximum page size of 100 employee_compensations.


  Notes:
   * Will null out calculated_at & totals if a payroll has already been calculated.
   * Will return the version param used for updating the payroll

  scope: `payrolls:write`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: put-v1-companies-company_id-payrolls-payroll_id-prepare
hidden: false
---