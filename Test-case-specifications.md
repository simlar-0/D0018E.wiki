# BDDs
## Feature: Product Browsing. 

    Scenario: Render Products
        Given I have a catalog

        When I enter the catalog

        Then I should see the available products
    
    Scenario: Visiting the product information page
        Given I have a catalog

        When I enter the catalog

        When I press a product link

        Then I should see the product information page

    Scenario: Load More products
        Given I have a catalog

        When I enter the catalog

        When I press an arrow
        
        Then I should see a list of new products
## Feature: Customer Login

    Scenario: Correct credentials
        Given I have login credentials

        Given I am on the login page

        When I enter correct password and email

        When I press login

        Then I should be logged in
    
    Scenario: Incorrect credentials
        Given I have login credentials

        Given I am on the login page

        When I enter incorrect password and email

        When I press login

        Then I should get an error message

## Feature: Register
    
    Scenario: Email exists
        Given I am on the register page

        When I fill in all fields

        When I use an email address that already exists in the DB

        Then I should get an error message

        Then No data will be changed or added
    
    Scenario: Unique email
        Given I am on the register page

        When I fill in all fields

        When I use an email address that does not already exists in the DB

        Then I should be added to the DB