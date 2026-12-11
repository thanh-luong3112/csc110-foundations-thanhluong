# Homework: Weekly Spending Tracker (Lists)

In this homework, you will write a program that looks at one week of spending and prints a short summary. You are given a list of 7 numbers. Each number is how much a person spent on one day, from Day 1 to Day 7. Your program will find the total, the average per day, the day with the most spending, and how many days went over a daily budget that the user types in.

## Learning outcomes

By completing this homework, you will be able to:
1. Write a function that uses a loop to go through a list and calculate a total and an average.
2. Trace through a list by index to find the largest value and the position where it appears.

## What you are given

Open `Thanh_HW.py`. It already has:
- The headers for the four functions you will write, and `main()`
- The spending list inside `main()`: `[12.50, 8.00, 23.75, 5.00, 15.25, 30.00, 9.50]`
- The lines at the bottom that start the program

You are responsible for:
- Writing the body of each function (replace `pass` with your code)
- Writing a docstring for every function (replace `"""Add your docstring here"""`)
- Adding comments that explain your code

Do not change the spending list or the code at the bottom of the file.

## Example output

When your program is finished and the user types `15` as the budget, it should print:

```
Enter your daily budget: $15
----- Weekly Spending Summary -----
Enter your daily budget: $15
Weekly Spending Summary
Total spent: 104.0
Average per day: 14.86
Highest day: Day 6 with 30.0
Days over budget: 3
```
## Testing your code

Try running your program with a few different budgets to make sure it works. The total, average, and highest day should always be the same (104.0, 14.86, and Day 6). Only the number of days over budget should change:

- Budget 15: 3 days over
- Budget 20: 2 days over
- Budget 30: 0 days over (Day 6 is exactly $30, so it does not count as over)
- Budget 0: 7 days over
- Budget 100: 0 days over
---

## Task 1: `get_total(spending)`

This function adds up every amount in the list and returns the total.

1. Remove `pass`.
2. Create a variable to keep a running total. Start it at 0.
3. Use a loop to go through each amount in `spending` and add it to the total.
4. Return the total.

## Task 2: `get_average(spending)`

This function returns the average amount spent per day.

1. Remove `pass`.
2. Find the total. You can call `get_total(spending)` instead of writing the loop again.
3. Divide the total by the number of days in the list. Use `len()` so your code still works if the list has a different number of days.
4. Return the average.

## Task 3: `find_highest_day(spending)`

This function finds the largest amount in the list and which day it happened.

1. Remove `pass`.
2. Do not use `max()`. You need to find the largest value yourself with a loop.
3. Create a variable for the highest amount so far. Start it at the first amount in the list.
4. Create a variable for the day of that amount. Start it at 1.
5. Loop through the list. Each time you find an amount bigger than the highest so far, update both variables.
6. Remember that list positions start at 0 but days start at 1. The amount at position 0 is Day 1.
7. Return both the highest amount and its day number.

## Task 4: `count_over_budget(spending, budget)`

This function counts how many days the person spent more than the budget.

1. Remove `pass`.
2. Create a counter that starts at 0.
3. Loop through the list. If an amount is greater than `budget`, add 1 to the counter.
4. Return the counter.

## Task 5: `main()`

1. Ask the user for a daily budget with `input()`, using the prompt `Enter your daily budget: $`. Convert the answer to a number with `float()`.
2. Call each of your four functions and save what each one returns in a variable.
3. Print the summary so it matches the example output above. Use round(number, 2) to round the total and the average to 2 decimal places.

---

There is more than one correct way to solve this homework. For example, you can loop by value or by position in Tasks 1 and 4, and you can use a `for` loop or a `while` loop. Choose the way that makes the most sense to you, and explain it in your comments.
