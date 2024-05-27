# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, firstname, lastname, phone number, and preferred password on a clearly laid out form.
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

* as a logged in in or logged out user i want to be able to see a list of cards of all the products provided
* i would like to be able to click on a individual product and see a more in depth view of the product
* i would like to see a name, image, price and the type of item it is in the product card 
* on the product details page `/products/:productId` i would like to see a name, images, price, description, size options, and a add to cart button

### Add a new product 
* as a logged in user i would like to be able to add a new product to the page
* i should be shown any errors on the form for creating this new product
* when i add the new product i would like it to show on the `/products` page so users can see it 

### Update a existing product 
* as a logged in user that created the product i would like an option to edit this product
* i would like there to be another form that shows any errors on trying to update this product `/products/:productId/edit`
* when i update the existing product i want the data on the product to update and show the new information 

### Deleting an existing product
* as a logged in user that created the product i would like an option to delete this product `/products/:productId/delete`
* when i click the delete a product button i would like it to be removed from the products list

# Reviews (Feature 2: CRUD)


### View Reviews 
* As a logged in user or logged out user i would like to be able to see the reviews with a start rating for each product
* As a logged in user i would like to be able to see my review if i posted one with a update/delete button
* On the review i would like to see a description, a star rating, the name of the reviewer and the date


### Post a review 
* as a logged in user i would like to be able to post a review with a description and a star rating
* when I'm on the `/products/:productId/reviews` page i would like to have a form where i can share my opinion of this product
* i want to be able able to write and submit this review and have it update in the reviews section


### Update a review 
* as a logged in user, if i created a review i would to be able to update it at `/products/:productId/review/:reviewId`
* i want to be able to click a button to update my review in case i changed my opinion of the product 
* i want to be able to change my star rating to my new rating 
* when i click update review button i would like the review data to change

### Delete a review
* as a logged in user if i created a review i would like to be able to delete it at `/products/:productId/review/:reviewId`
* when i delete this review i would like a button to come back to post another review if i ever decide to
* i would like the website to delete all of the data and update the review information

