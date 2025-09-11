---
title: Create a general ledger report
excerpt: >-
  Create a general ledger report for a payroll. The report can be aggregated by
  different dimensions such as job or department.


  Use the `request_uuid` in the response with the [report GET
  endpoint](../reference/get-reports-request_uuid) to poll for the status and
  report URL upon completion. The retrieved report will be generated in a JSON
  format.


  scope: `company_reports:write` OR `company_reports:write:general_ledger`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: post-payrolls-payroll_uuid-reports-general_ledger
hidden: false
---