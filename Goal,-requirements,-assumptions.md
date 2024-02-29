# Goal
Implement a minimalistic e-commerce platform with basic user authentication, product management, and order processing features.

# Requirements

- Minimalistic website (\textbf{requirement met})
- The database should (at least) contain tables for Assets, Customers and Orders. (\textbf{requirement met})
- There is a counter for how many items there are in stock of a certain asset, or at least another variable data. (\textbf{requirement met})
- Structured documentation. (\textbf{requirement met})
- Shopping basket with the ability to add and subtract assets from it, which is persisted in the database. (\textbf{requirement met})
- (Optional) Parallelism / load tests. 
- Allow customers to grade and comment particular assets. (\textbf{requirement met})
- Customer login system (\textbf{requirement met})
- Admin login system (\textbf{requirement met})
- Different roles for store manager / admin (where admin is an extension of the manager role). (\textbf{requirement met})
- Password hashing (\textbf{requirement met})
- Passwords saved in own table, so that they are not accidentally queried. (\textbf{requirement met})

# Assumptions
- Security is not important in this project, no measures will be taken to protect data or prevent malicious activity. Any measures taken are purely intended as training on best practices (such as password hashing), and should NOT be seen as secure.
- No returns or refunds are supported.
- No compliance with GDPR or any similar privacy-oriented regulation.
