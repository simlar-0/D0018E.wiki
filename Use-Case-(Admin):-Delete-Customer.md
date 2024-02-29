# Use Case: Delete Customer (Admin)

|Participating Actors|
|-|
|Admin|

|Entry Conditions|
|-|
|Currently viewing customer list|

|Exit Conditions|
|-|
|Pressed on a any link|
|Pressed "remove customer"|

## Event Flow
1. Admin presses "remove" on the row of a customer.
2. The customer is then removed from the DB, and the removal is cascaded into all dependent tables.