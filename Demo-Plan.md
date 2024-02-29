# Demo Plan
## Before Demo
1. Create additional customers: 
   - `customer1@demo.ltu`
   - `customer2@demo.ltu`
2. Create multiple orders for every customer (cart + some confirmed orders).
3. Prepare an image to be used for a new product.
## During Demo
1. Open three incognito browsers.
### Browser 1 (Customer)
1. Register new user `new@demo.ltu`.
2. Edit profile.
3. Show that the profile changed.
4. Add some (at least 3) products to cart, with different amounts each. Try to add more than available in stock.
3. Go to cart:
   1. Increase the amount of one product.
   2. Decrease the amount of another product to 0.
   3. Leave one product unchanged.
   4. Update cart.
   5. Checkout.
5. Repeat step 4.
### Browser 2 (Manager)
1. Login as manager `manager@demo.ltu`.
2. Show role separation is working:
   1. Open customer view list.
   2. Try to remove a customer (should not work).
3. Manage orders:
   1. Change order status of `new@customer.ltu`.
4. Add a product with prepare image.
5. Change a product (not in cart): change all fields except image
6. Change a product (in cart): change all fields except image
### Browser 1 (Customer)
1. View orders, see that the status changed by the manager is updated.
2. Add a newly added product to cart.
3. Add a newly changed product to cart.
4. Checkout.
### Browser 3 (Admin)
1. login as admin `admin@demo.ltu`.
2. Show role separation is working:
   1. Open customer view list.
   2. Remove `customer1@demo.ltu`.
   3. Change the information of `customer2@demo.ltu`.