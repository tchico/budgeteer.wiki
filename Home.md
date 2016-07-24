Welcome to the budgeteer wiki!
![](https://github.com/tchico/budgeteer/blob/master/docs/Screen%20Shot%202016-07-24%20at%2019.48.43.png?raw=true)
# Functionalities

## Authentication
* Create account via oAuth
* Account recovery
* Forgot password

## Categories
* Create categories (Income/Expense) DONE
* Create Sub-categories DONE
* When creating a category, add it to existing budgets. DONE
* When deleting a category, verify if it's being used in any budget. (add/remove parent category if becomes a leaf) DONE
* Should just make it marked as deleted for compatibility with past budgets.

## Budget
* Have a table with a column per month, and a row per category where I can set the budget for each month/category. DONE
* Have a top table with the summary of the income, expense, and balance.Updated automatically when I modify the budget. DONE
* Distinct table sections to the income and expense sections of the budget. Use row grouping or nesting. DONE
* Highlight the current month with a strong border around the column or a different shade.
* Colour the categories that are in the red. Place an icon. Hover over the icon for explanation.
* Toggle the real income/data for comparison of values
* Slide bar view for all the categories in the current month

## Accounts:
* Add accounts(init balance, bank, name)

## Transactions:
* Add manual transaction(account, date, description, amount, labels)
* import csv from bank. Allow to define the format.

## Dashboard:
* Top categories, cool charts
* Alarms
* Goals progress
* Bills timeline

## Goals:
* Saving goals.
* Progress chart.
* list of transactions per goal

## Forecast:
* Plan for upcoming expenses, using the calendar as support.
* Preview how your account balances are going to change with time.

## Reminders:
* Calendar for the bills or reminders. Send email.

## Tour: 
* for first time users