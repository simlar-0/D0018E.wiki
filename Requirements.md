# Assumptions
- Security is not important in this project, no measures will be taken to protect data or prevent malicious activity.
# Requirements
- Minimalistic website
- The database should (at least) contain tables for Assets, Customers and Orders.
- There is a counter for how many items there are in stock of a certain asset, or at least another variable data.
- Structured documentation.
- Shopping basket with the ability to add and subtract assets from it, which is persisted in the database.
- (Optional) Parallelism / load tests.
- Allow customers to grade and comment particular assets.
- Customer login system
- Admin login system
- Different roles for store manager / admin (where admin is an extension of the manager role).
- Password hashing
- Passwords saved in own table, so that they are not accidentally queried.