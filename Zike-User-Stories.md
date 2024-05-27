# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, firstname, lastname, , and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.



### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying restaurants and there items.
     * I would like to show a logout button only when i am logged in 


# Products (Feature 1: CRUD)

### When on the `/products` page on the zike site

### View Products

* As a logged in in or logged out user i want to be able to see a list of cards of all the products provided
* I would like to be able to click on a individual product and see a more in depth view of the product
* I would like to see a name, image, price and the type of item it is in the product card 
* On the product details page `/products/:productId` i would like to see a name, images, price, description, size options, and a add to cart button

### Add a new product 
* As a logged in user i would like to be able to add a new product to the page
* I should be shown any errors on the form for creating this new product
* When i add the new product i would like it to show on the `/products` page so users can see it 

### Update a existing product 
* As a logged in user that created the product i would like an option to edit this product
* I would like there to be another form that shows any errors on trying to update this product `/products/:productId/edit`
* When i update the existing product i want the data on the product to update and show the new information 

### Deleting an existing product
* As a logged in user that created the product i would like an option to delete this product `/products/:productId/delete`
* When i click the delete a product button i would like it to be removed from the products list

# Reviews (Feature 2: CRUD)


### View Reviews 
* As a logged in user or logged out user i would like to be able to see the reviews with a start rating for each product
* As a logged in user i would like to be able to see my review if i posted one with a update/delete button
* On the review i would like to see a description, a star rating, the name of the reviewer and the date


### Post a review 
* As a logged in user i would like to be able to post a review with a description and a star rating
* When I'm on the `/products/:productId/reviews` page i would like to have a form where i can share my opinion of this product
* I want to be able able to write and submit this review and have it update in the reviews section


### Update a review 
* As a logged in user, if i created a review i would to be able to update it at `/products/:productId/review/:reviewId`
* I want to be able to click a button to update my review in case i changed my opinion of the product 
* I want to be able to change my star rating to my new rating 
* When i click update review button i would like the review data to change

### Delete a review
* As a logged in user if i created a review i would like to be able to delete it at `/products/:productId/review/:reviewId`
* When i delete this review i would like a button to come back to post another review if i ever decide to
* I would like the website to delete all of the data and update the review information


# Shopping Cart (Feature 3: CRUD)

### View shopping cart
* As a logged in user i would like to be able to see my shopping cart and all the items that i want inside of it
* I would like a remove button, and a interface to display an image of what the item is and the price of the cart with a checkout button
* When i click on the shopping cart icon i would like a pop up of the cart on the right side of the screen

### Post in shopping cart
* As a logged in user i would like to be able to add products that i like from the products page
* I would like an add button to add to the shopping cart with whatever products i want
* I would like it to update whenever i change items

### Update my shopping cart 
* As a logged in user i would like to be able to update whats in my cart 
* When there is nothing in my cart i would like to be able to add a new product item

### Delete menu item from my cart
* As a logged in user i would like to be able to delete any items that are in my cart
* I would like there to be a delete button
* When i click the delete button i would like menu item i want deleted to be taken out of my cart

### Checkout items in my cart
* As a logged in user i would like to be able to checkout the items that are in my cart
* I would like a checkout button with the subtotal of the cart
* When i click checkout i would like my cart to be empty and i would like to get information on my order
* I would also like the subtotal to be reset to 0.00


# Favorites (Feature 4: CRUD)

### View favorite items
* As a logged in user i would like to be able to see a list of all the products that i have favorited
* On this page i would like to be able to click on the product card and have it take me to its details

### Add a new favorite item
* As a logged in user i would like there to be a heart button and when its clicked it adds that item to my favorites page

### Delete a favorite item 
* As a logged in user that added favorite items to the favorites page i would like to be able to delete them from my favorites page





