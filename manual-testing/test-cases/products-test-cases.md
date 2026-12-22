# SauceDemo Products Module – Test Cases

## TC09: Verify Product Information and Controls are Displayed Correctly

Test Case ID: TC09



Test Case Title: Verify Product Information and Controls are Displayed Correctly



Priority: Medium



Preconditions:

- SauceDemo web application is active and running
- User is logged in
- Products page has successfully loaded
- User is on Products page



Test Data:

- N/A - No specific input data is required



Steps To Execute:

- Verify that each product has a price
- Verify that each product has a name
- Verify that each product has a corresponding picture
- Verify that each product has a description
- Verify that each product has the add to cart option
- Verify that cart icon is visible



Expected Results

- Each product name is visibly displayed and associated with its corresponding product.
- Each product description is displayed under its corresponding product.
- Each product image is displayed alongside its corresponding product.
- Each product price is visible.
- An Add to Cart button is visible for each product.
- The cart icon is visible on the Products page.

## TC10: Verify Add To Cart Functionality

Test Case ID: TC10

Test Case Title: Verify Add To Cart Functionality

Priority: High

Preconditions:

- SauceDemo web application is active and running
- User is logged in
- Products page has successfully loaded
- User is on Products page

Test Data:

- Sauce Labs Backpack

Steps To Execute:

- Locate the Sauce Labs Backpack
- Click its  Add to Cart Button
- Observe the  button and cart icon
- Click the cart icon.
- Verify that Sauce Labs Backpack appears in the cart.

Expected Results

- The Add to Cart button changes to Remove.
- A cart badge appears on the cart icon and displays 1.
- The user remains on the Products page immediately after clicking Add to Cart.
- Sauce Labs Backpack appears in the cart after navigating to it.

## TC11: Verify Remove from Cart Functionality
Test Case ID: TC11

Test Case Title: Verify Remove from Cart Functionality

Priority: High



Preconditions:

- SauceDemo web application is active and running
- User is logged in
- Products page has successfully loaded
- Sauce Labs Backpack has been added to Cart
- User is on Products page


Test Data:

- Sauce Labs Backpack


Steps To Execute:

- Locate the cart icon
- Click the cart icon
- Locate Sauce Labs Backpack in the cart.
- Click its Remove button.
- Verify that Sauce Labs Backpack has been removed from the cart.


Expected Results

- Sauce Labs Backpack is removed from the Cart
- Cart badge disappears from Cart Icon
- User remains on the cart page immediately after removing item from cart

## TC12: Verify Cart Persistence
Test Case ID: TC12

Test Case Title: Verify Cart Persistence

Priority: Medium

Preconditions:
- SauceDemo web application is active and running
- User is logged in
- Products page has successfully loaded
- User is on Products page

Test Data:
- Sauce Labs Backpack
- Sauce Labs Fleece Jacket

Steps To Execute:
- Locate Sauce Labs Backpack
- Click on its Add to Cart button
- Locate Sauce Labs Fleece Jacket
- Click on its Add to Cart button
- Verify that both items have been added to cart 
- Observe the cart badge
- Refresh the page
- Open the cart
- Verify that both products are still present

Expected Results:
- User remains logged in after refreshing.
- Both Sauce Labs Backpack and Sauce Labs Fleece Jacket remain in the cart.
- Cart badge continues displaying 2.
- User remains on the Products page immediately after refreshing.

## Verify Product Sorting by Name (Ascending Order)
Test Case ID: TC13

Test Case Title: Verify Product Sorting by Name (Ascending Order)

Priority: Low

Preconditions:
- SauceDemo website should be active and running
- User should be logged in
- User should be on Products page

Test Data:
- Name(A-Z) dropdown option
- Products displayed on Products page

Steps to Execute:
- Locate the product sorting dropdown
- Click on the dropdown 
- Select Name (A-Z)

Expected Results:

- Products are displayed in alphabetical order, from A to Z.
- User remains on the Products page
- Sorting dropdown displays Name (A to Z) 

## Verify Product Sorting by Name (Descending Order)

Test Case ID: TC14

Test Case Title: Verify sorting by name (Descending Order)

Priority: Low

Preconditions:
- SauceDemo app should be active and running
- User should be logged in to SauceDemo web app
- User should be on the products page

Test Data:
- Name (Z to A) dropdown option
- All products displayed on Products page

Steps to Execute:
- Locate the product sorting dropdown
- Click the dropdown
- Select Name (Z to A)

Expected Result:
- Products are arranged in reverse alphabetical order, (from Z to A) based on the product name
- User remains on Products page
- Sorting dropdown displays Name (Z to A)


## Verify Product Sorting by Price (Ascending Order)

Test Case ID: TC15

Test Case Title: Verify Product Sorting by price (Ascending Order)

Priority: Low

Preconditions:
- SauceDemo app should be active and running
- User should be logged in to SauceDemo web app
- User should be on the products page

Test Data:
- Price (low to high) dropdown option
- All products displayed on Products page

Steps to Execute:
- Locate the product sorting dropdown
- Click the dropdown
- Select Price (low to high)

Expected Result:
- Products are arranged in order, from cheapest to most expensive
- User remains on Products page
- Sorting dropdown displays Price (low to high)


## Verify Product Sorting by Price (Descending Order)
Test Case ID: TC16

Test Case Title: Verify Product Sorting by price (Descending Order)

Priority: Low

Preconditions:
- SauceDemo app should be active and running
- User should be logged in to SauceDemo web app
- User should be on the products page

Test Data:
- Price (high to low) dropdown option
- All products displayed on Products page

Steps to Execute:
- Locate the product sorting dropdown
- Click the dropdown
- Select Price (high to low)

Expected Result:
- Products are arranged in  descending order of price, from most expensive to cheapest
- User remains on Products page
- Sorting dropdown displays Price (high to low)