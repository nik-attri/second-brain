---
author: Emmanuel Odolokor
fetched_at: '2026-12-18T08:59:05.285840Z'
id: a66a01d82251
lane: lead
published: ''
source: linkedin
title: 'Beyond 30 Days of Tech — Lesson 4: Using the IF Function in Excel 📊


  Imagine managing stock for a business that sells la'
url: https://www.linkedin.com/posts/emmanuel-odolokor-600479340_tsacademy-learningwithts-30daysoftech-activity-7539610228737261569-piZ4
---

Beyond 30 Days of Tech — Lesson 4: Using the IF Function in Excel 📊

Imagine managing stock for a business that sells laptops, monitors and other IT equipment.

How do you quickly identify which products need to be reordered without checking every quantity manually?

This is where the IF function becomes useful.

The IF function allows Excel to check a condition and return one result if the condition is TRUE and another if it is FALSE.

Let's use a practical inventory example.

Product | Available Stock | Stock Status

HP Laptop | 15
Dell Laptop | 5
Lenovo Laptop | 10
HP Monitor | 3

Assume the business has set a minimum stock level of 10 units.

We want Excel to display "Reorder" whenever available stock is below 10, and "Stock Available" otherwise.

Step 1: Click cell C2, where you want the stock status to appear.

Step 2: Enter this formula:

=IF(B2<10,"Reorder","Stock Available")

Step 3: Press Enter, then drag the formula down to apply it to the remaining products.

Here's what the formula means:

B2<10 — Excel checks whether the available stock is below 10.

"Reorder" — Excel displays this if the condition is TRUE.

"Stock Available" — Excel displays this if the condition is FALSE.

The expected results are:

HP Laptop — Stock Available
Dell Laptop — Reorder
Lenovo Laptop — Stock Available
HP Monitor — Reorder

Notice that Lenovo Laptop has exactly 10 units, so Excel displays "Stock Available" because our condition checks for quantities strictly below 10.

The general structure of the IF function is:

=IF(logical_test,value_if_true,value_if_false)

Where can this be useful in business?

1. Inventory management — identify products that need restocking.
2. Procurement — flag quotations that exceed an approved budget.
3. Sales — identify whether sales targets have been achieved.
4. Operations — classify deliveries as early, on time or delayed.
5. Finance — identify expenses that exceed an approved limit.

One thing I'm learning is that Excel is not just about calculating figures. It can also help turn business rules into automatic decisions and make information easier to act on.

Where else do you think the IF function could be useful in your work or business?

Let's keep learning and growing together!

#TSAcademy #LearningWithTS #30DaysOfTech #MeninTech #LearninginPublic #Consistency #Excel #ExcelFormulas #IFFunction #DataAnalytics #MicrosoftExcel #InventoryManagement #Procurement #BusinessAnalytics #DataDrivenDecisions #DigitalSkills #ExcelForBusiness #NigeriaTechCommunity
