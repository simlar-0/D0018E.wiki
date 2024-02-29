When designing the database schema, some of our considerations revolved around identifying proper entities and relationship to aid in a straightforward backend implementation.

The main challenge of this design is how to implement the purchasing process, i.e. from adding products to cart to finalising the purchase. Our design involved the following structure:

- Each customer can have multiple orders.
- Each order contains multiple order lines, with each line representing a product containing details such as quantity, unit price and sub total amount.
- The status of each order is linked to an order status table, functioning as a lookup table with statuses such as "In cart" and "Shipped".
- The cart is treated as any other order, just with the specific order status "In cart".
- The unit price, sub total amount along with stock inventory for each product in the order is set when either: a product is added to the cart or a quantity is changed. I.e. if the product price is changed when the product is in cart or checked out it will not affect the order lines.

Another challenge is the implementation of reviews and ratings functionality. We had some limitations in mind when designing the Review entity:

- A customer should only be able to place a review if the customer has bought the product.
- The customer can only place one review per product.

Our solution consists of using a composite primary key consisting of  both customer and product ID, hence ensuring the second point above.  The constraints are also ensured by the backend. 

The isolation of Customer and Manager user roles into separate tables, along with the storage of passwords in different tables, was implemented to ensure basic security measures. By maintaining user details and passwords in separate entities, the risk of inadvertently exposing password information through queries on the user table is assured.

See the E-R diagram below.

Database schema:

![](https://github.com/simlar-0/D0018E/blob/main/docs/db_schema_img.png?raw=true)



