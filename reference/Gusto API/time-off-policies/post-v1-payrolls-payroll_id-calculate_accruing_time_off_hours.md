---
title: Calculate accruing time off hours
excerpt: >-
  Returns a list of accruing time off for each time off policy associated with
  the employee.


  Factors affecting the accrued hours:
    * the time off policy accrual method (whether they get pay per hour worked, per hour paid, with / without overtime, accumulate time off based on pay period / calendar year / anniversary)
    * how many hours of work during this pay period
    * how many hours of PTO / sick hours taken during this pay period (for per hour paid policies only)
    * company pay schedule frequency (for per pay period)

  If none of the parameters is passed in, the accrued time off hour will be 0.


  scope: `payrolls:read`
api:
  file: 6849c59bfada9d2458b1bbd0.json
  operationId: post-v1-payrolls-payroll_id-calculate_accruing_time_off_hours
hidden: false
---