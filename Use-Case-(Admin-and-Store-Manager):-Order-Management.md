# Use Case: Order Management (Admin and Store Manager)

|Participating Actors|
|-|
|Admin|
|Store Manager|

|Entry Conditions|
|-|
|Link in admin panel|

|Exit Conditions|
|-|
|Pressed on any link|

## Event Flow
1. All customer orders (excluding cart) are shown in a list, sorted by status.
2. The admin/manager can click on the status of any given order and choose a new status from the drop-down list.
3. Upon choosing a new status, the DB is immediately updated and the page reloaded.