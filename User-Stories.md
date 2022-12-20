# User Stories

## Users

### Sign Up

* As an unregistered and unauth user, I want to be able to sign up via a sign-up form
  * At the '/sign-up' page I'd like to:
    * Be prompted to enter an email, my first and last name, a username and a password on a clear form
    * After signing up, I would like to be logged in and redirected to the home page
  * If at '/sign-up' incorrect/invalid data is entered on the form:
    * The site should inform of failed validations and reset the form with my valid entries so errors may be corrected 

### Log In

* As a registered/auth user, I want to be able to log in to the site via a login form
  * At the '/login' page I'd like to:
    * Be able to enter my email or username and password on a clear form
    * After successfully logging in, site redirects to user main page
  * If at '/login' incorrect/invalid data is entered on the form:
    * The site should inform of failed validations and reset the form with my valid entries so errors may be corrected

### Demo user

* As an example, I want to find an easy and clear way to visit the site as a guest without '/sign-up' or '/login'
  * At the main splash page of the site I'd like to:
    * Have a 'Demo User' button available to click with default access to the site as a normal user
    * This 'Demo User' should have pre-populated data as well as access to common site features to check out various CRUD aspects 
***


## Products

### Product Listings
As a user, I want to see a list of all products, so I can view products instead of having to look at each individually. I would also like to be able to add any item I wish to sell to that product listing.

Acceptance Criteria:
* A grid of products showing off avg reviews, and price.
* When I click on a product tile I want to see the details of the product.
* The list is scrollable
* There will be a button I can select that will prompt me to fill out the required info to add a product
* After submitting my new product I will be redirected to the product's detail page

### Product Details
As a user, I want to see a product's detail page, which includes more photos, and reviews so I can learn more about the product.
If I own the product I would like to be able to edit the details of or remove my product from the list of all products

Acceptance Criteria:
* Photos on reel you can click through
* Product name, price, rating, description
* Reviews with the user who left the review
* Having the ability to add the product to my cart
* There will be a button I can select that will have my products current information prefilled where I can then change that information
* If I own the product there will be a button displayed that will allow me to delete that product from product listings, but not before asking me if I'm sure I want to delete it
***

## Shopping Cart
As a user, I want to be able to place products I browse through the listing to my shopping cart. If I no longer want to purchase the product I want to be able to remove it from my shopping cart or be able to update the number of that product I have in my cart.

Acceptance Criteria:
* Preview image of product
* Product name, price, description
* Total
* Checkout button
* Remove from cart button
* Drop down you can use to select number of items
***

## Reviews
As a customer, I want to be able to review a product that I had previously purchased.

Acceptance Criteria:
* A customer is able to rate their purchase
* A customer is able to leave a comment / review of the product they purchased
* A customer is able to delete or edit a review if they no longer wish to include it
***

## Wishlist
As a user, If I come across any products that I do not wish to purchase right away, I would like to be able to add them to a wish list. This wish list will show all the products that I have added, where I can remove any products I no longer wish to have there, or edit the amount of one product in that list.

Acceptance Criteria:
* On a products detail page there should be a button that will allow me to add a product to my wish list
* That button will navigate me to my wish list where I can see all the products I have added to that list
* On that list there will be buttons belonging to a product's tile that will allow me to edit the details of that product
* On that list there will be buttons belonging to a product's tile that will allow me to delete that product, removing from my wishlist