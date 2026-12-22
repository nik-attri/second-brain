---
author: Elice Bassey
fetched_at: '2026-12-22T09:41:55.223223Z'
id: c0de99870986
lane: lead
published: ''
source: linkedin
title: 'Calculating Time Differences and Working Hours in Excel


  Let''s imagine you''re managing employee attendance in a company.'
url: https://www.linkedin.com/posts/elisha-bassey_exceltipswithelice-microsoftexcel-excelforbeginners-activity-7541073193420320768-RpPn
---

Calculating Time Differences and Working Hours in Excel

Let's imagine you're managing employee attendance in a company.

At the end of the day, you need to answer some questions:

- How many hours did each employee work?
- How much time should we deduct for lunch breaks?
- What happens when someone works overnight?
- How do we calculate the total hours worked by everyone?

You could calculate all these manually, but why do that when Excel can help?

Today, we're learning how to calculate time differences and working hours in Excel. Let's get into it! 👇

1. Calculating the difference between two times

Suppose an employee resumes at 8:00 AM and closes at 5:00 PM.

How many hours did the employee spend at work?

If:

- A2 contains the start time.
- B2 contains the end time.

Use:

=B2-A2

Excel returns 9:00, meaning 9 hours.

Simple, right?

This works when the start and end times are on the same day.

2. Understanding time formatting

Here's something interesting about Excel.

Excel doesn't store time the same way we normally write it. It stores time as a fraction of a 24-hour day.

For example:

- 6:00 AM = 0.25
- 12:00 PM = 0.50
- 6:00 PM = 0.75

This is why time formatting matters.

Two useful formats are:

- "h:mm" – displays hours and minutes.
- "[h]:mm" – displays accumulated hours, even when the total exceeds 24 hours.

For example, if your employees collectively work 27 hours, "[h]:mm" displays 27:00 instead of resetting to 3:00.

3. Calculating working hours after breaks

Let's say an employee:

- Starts at 8:00 AM.
- Closes at 5:00 PM.
- Takes a one-hour lunch break.

The employee spent 9 hours at work, but actually worked for 8 hours.

We can calculate that using:

=(B2-A2)-C2

Where:

- A2 = Start time
- B2 = End time
- C2 = Break duration

Result: 8 hours.

Remember to enter the break as a valid Excel time value, not ordinary text.

4. What happens when someone works overnight?

Now let's make things a little more interesting.

Imagine an employee starts work at 10:00 PM and finishes at 6:00 AM the following morning.

If you use ordinary subtraction:

=B2-A2

Excel may return a negative time because it sees 6:00 AM as earlier than 10:00 PM.

We can handle this with the "MOD()" function:

=MOD(B2-A2,1)

The result is 8 hours.

The "MOD()" function helps us calculate the duration across midnight when the shift lasts less than 24 hours.

5. Calculating total working hours

What if you have several employees?

Instead of adding their working hours manually, use:

=SUM(E2:E4)

This adds all the durations in the selected cells.

Just remember to format the total cell as:

[h]:mm

This is especially important when the accumulated hours exceed 24 hours.

6. Can we do this in Power Query?

Absolutely!

Power Query can also calculate time differences, especially when you're preparing attendance records for repeated analysis.

Here's the basic process:

1. Convert your attendance data into an Excel Table.
2. Go to Data → From Table/Range.
3. Confirm that your Start Time and End Time columns have the Time data type.
4. Select Add Column → Custom Column.
5. Enter:

Duration.TotalHours([End Time] - [Start Time])

This creates a new column containing the duration in decimal hours.

For example, 8:00 AM to 5:00 PM returns 9.

If you're working with overnight shifts, it's better to use full date-time values:

Duration.TotalHours([End DateTime] - [Start DateTime])

You can then subtract break hours if necessary.

The advantage is that Power Query saves the transformation and can repeat it when you refresh your data.

7. Excel formulas vs Power Query

Here's how to think about both tools:

Excel formulas

- Great for interactive attendance worksheets.
- Useful for calculating breaks and overnight shifts.
- Results update when the referenced cells change.

Power Query

- Great for preparing large attendance datasets.
- Useful when you repeat the same cleaning and calculation process.
- Saves transformation steps for future refreshes.

Neither tool replaces the other. Understanding when to use each is what makes you more effective.

Let's test your understanding! 🧠

A company has three employees with the following attendance records:

Employee| Start| End| Break
Alex| 8:00 AM| 5:00 PM| 1 hour
Rita| 8:30 AM| 4:30 PM| 30 min
Mark| 10:00 PM| 6:00 AM| None

Assume Mark's shift ends the following morning.

Your tasks:

1. Calculate Alex's working hours.
2. Calculate Rita's working hours.
3. Calculate Mark's overnight working hours.
4. Calculate their combined working hours.

Bonus question: Why should we format the total cell as "[h]:mm"?

Drop your answers in the comments. Let's see who gets everything right!

We're gradually moving beyond basic Excel operations and learning how to solve real workplace problems.

Excel Tips with Elice – Day 52. 📊

#ExcelTipsWithElice #MicrosoftExcel #ExcelForBeginners #PowerQuery #DataAnalytics #ExcelLearning
