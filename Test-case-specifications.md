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

## Feature: Customer profile

    Scenario: View Orders
        Given I am logged in as a customer

        Given I press the view orders button in my profile

        When I have previously made orders

        Then All of my orders should appear in the page

    Scenario: Edit Profile
        Given I am logged in as a customer

        Given I press the edit profile button in my profile sidebar

        When I change my details

        Then My details should be updated

## Feature: Cart

    Scenario: Add to cart
        Given I am logged in as a customer

        Given I have a catalog

        When I press the add to cart button

        When The amount of items I have chosen is X

        Then X items should be added to my cart
    
    Scenario: View cart
        Given I am logged in as a customer

        Given I have 0 to X items in my cart

        When I press the view cart button

        Then I should see all items in my cart

    Scenario: Update cart
        Given I am logged in as a customer

        Given I have 0 to X items in my cart

        When I change the amount of items in my cart
        
        And I press the update cart button

        Then The amount of items in my cart should be updated
    
    Scenario: Checkout
        Given I am logged in as a customer

        Given I have more than 0 items in my cart

        When I press the checkout button

        Then I should get a confirmation

        Then The cart should be added to my past orders

        Then All items should be removed from my cart

## Feature: Review

    Scenario: Leave a review
        Given I am logged in as a customer

        Given I am on a product page

        Given I have previously purchased this product

        Given I have not prevously reviewd this item

        When I clicked on the amount of stars I want to given

        Then My ranking should be added to the product

        Then If I have given a comment, then the comment should be added to the product

## Feature: Management of products
    Scenario: Show a list of products
        Given I am logged in as a manager or admin

        And I am in the admin panel

        When I press the Manage products button in the admin side panel

        Then A list of all products should appear on the screen
        

    Scenario: Add a new product
        Given I am logged in as a manager or admin

        And I am in the Manage products page

        When I press the Add product button

        Then A form to add a new product should appear on the screen

        When I fill in the product details

        And I press the Add product button

        Then The product should be added to the list of products

    Scenario: Edit a product
        Given I am logged in as a manager or admin

        And I am in the Manage products page

        When I press the product name link

        Then A form to edit the product should appear on the screen

        When I change the product details

        And I press the Apply changes button

        Then The product details should be changed

    Scenario: Change product status
        Given I am logged in as a manager or admin

        And I am in the Edit product page

        When I select the status of the product

        And I press the Apply changes button

        Then The product status should be changed

## Feature: Management of orders
    Scenario: Load order list
        Given I am logged in as an admin or store manager

        And there are non-cart orders in the DB

        When I press on manage orders in the admin panel

        Then I will see a list of all non-cart orders in the DB

    Scenario: Change order status
        Given I am logged in as an admin or store manager

        And there are non-cart orders in the DB

        And I am viewing the orders list

        When I pick a new status from the dropdown list of an order

        Then the order status will be updated in the DB

        And the page will update accordingly


## Feature: Management of customers
    Scenario: Show a list of customers
        Given I am logged in as a manager
        
        When I press Customer button

        Then a webpage with customer list should appear on the screen

    Scenario: Show Customer orders list
        Given I am logged in as a manager

        Given I have the customer list open

        When I click order link  in a list entry

        Then a webpage with customer order list should appear on the screen
    
    Scenario: Edit customer information
        Given I am logged in as a manager

        Given I have the customer list open

        When I click edit link in a list entry

        Then a webpage with customer information appear on the screen

        When I edit the information on the screen and click Apply button

        Then a message confirming that account information was changed

    Scenario: Delete a  customer account
            Given I am logged in as a manager

            Given I have the customer list open

            When I click remove link in a list entry

            Then the customer account is deleted from the database and the list
