## Spots
### Landing Page - List of All Spots
* On the landing page of the site, there is a tile list of all the spots.
* Each spot tile in the tile list has a thumbnail image, the city, and the state of the spot.
* Each spot tile in the tile list has a tooltip with the name of the spot as the tooltip's text.
* Each spot tile in the tile list has a star rating of "New" (if there are no reviews for that spot) or the average star rating of the spot as a decimal.
* Each spot tile in the tile list has the price for the spot followed by the label "night".
* Clicking any part of the spot tile navigates to that spot's detail page.

### View Spot Details
* On the spot's detail page, the following information is present:
  * Heading: Spot Name
  * Location: City, State, Country
  * Images:
     * 1 large image
     * 4 small images
  * Text:
     * Hosted by firstName lastName
     * Paragraph: Description
     * Callout information box on the right, below the images
* The callout information box on the right of the spot's detail page states the price for the spot followed by the label "night", and has a "Reserve" button.
* When the "Reserve" button on the spot's detail page is clicked, it opens an alert with the text "Feature coming soon".

### Create a New Spot
* There is a "Create a New Spot" button in the navigation bar to the left of the User Menu button for logged-in users.
* Upon clicking the "Create a New Spot" button, the user is navigated to a blank form to gather the data for a new spot.
* On the new spot form, there is a title at the top with the text "Create a New Spot".
* The first section includes:
  * A heading of "Where's your place located?"
  * A caption of "Guests will only get your exact address once they booked a reservation."
  * Text inputs with labels and placeholders for "Country", "Street Address", "City", and "State" ("Latitude" and "Longitude" inputs are optional for MVP)
* The second section includes:
  * A heading of "Describe your place to guests"
  * A caption of "Mention the best features of your space, any special amenities like fast wifi or parking, and what you love about the neighborhood."
  * A text area with a placeholder of "Please write at least 30 characters"
* The third section includes:
  * A heading of "Create a title for your spot"
  * A caption of "Catch guests' attention with a spot title that highlights what makes your place special."
  * A text input with a placeholder of "Name of your spot"
* The fourth section includes:
  * A heading of "Set a base price for your spot"
  * A caption of "Competitive pricing can help your listing stand out and rank higher in search results."
  * A number input with a placeholder of "Price per night (USD)"
* The fifth section includes:
  * A heading of "Liven up your spot with photos"
  * A caption of "Submit a link to at least one photo to publish your spot."
  * Five text inputs where the first input has a placeholder of "Preview Image URL" and the rest of the inputs have a placeholder of "Image URL".
* The submit button has the text of "Create Spot"
* Validation messages show at the top of the form or under each field error if the user tries to submit an incomplete form. Examples:
  * A Required Field: " is required" (e.g. "Price per night is required", etc.)
  * A Description Min Length: "Description needs 30 or more characters"
  * Out of the five image URL inputs, only the first Image URL input (the Preview Image URL) is required
* When a spot is successfully created, the user is automatically navigated to the new spot's detail page.
* Navigating away and back to the create spot form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

### Manage Spots
* When opening the user drop-down menu and selecting "Manage Spots", it navigates the user to the spot management page which shows the the list of all the spots created by the user.
* The spot management page contains a heading with the text "Manage Spots".
* If no spots have been posted yet by the user, a "Create a New Spot" link is shown, which links to the new spot form page, instead of the spot list.
* The spot management page contains a spot tile list similar to the one in the landing page (thumbnail image, location, rating, price).
* Each spot in the spot tile list on the spot management page contains an additional two buttons, "Update" and "Delete" buttons, below the city and state.
* Clicking any part of the spot tile navigates to that spot's detail page.

### Update a Spot
* Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form, which looks the same as the create a new spot form, but:
  * Pre-populated with the values stored in the database for the spot that was clicked
  * The title changed to "Update your Spot"
  * The submit button text of "Update your Spot"
  * Image URL inputs on the update spot form are optional for MVP.
* When the update form submission is successful, the user is navigated to the updated spot's details page.
* The updated spot's detail page displays the updated information. No refresh should be necessary.

### Delete a Spot
* Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that contains:
  * A title: "Confirm Delete"
  * A message: "Are you sure you want to remove this spot?"
  * A red button: "Yes (Delete Spot)"
  * A dark grey button: "No (Keep Spot)".
* After a spot is deleted, it is removed from the spot list in the spot management page and in the landing page. No refresh should be necessary.

## Reviews
### View Rating and Reviews
* When viewing the home page, each spot tile in the tile list shows the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name. The average star rating has a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
* When viewing a spot's detail page, the review summary info are in two different places, the callout information box and the heading before the list of reviews. The review summary info shows the average star rating of all the reviews for that spot and the review count for that spot.
* The average star rating in the spot's detail page should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
* If there are no reviews for the spot, the text, "New", is next to the star icon instead.
* The review count on the spot's detail page is an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").
* If the review count is 1, it shows "1 Review" (not "1 Reviews").
* There is a centered dot (·) between the star rating and the review count
* If the review count is zero (there are no reviews yet for this spot), it does not show the centered dot or the review count (only the average star rating should be displayed)
* When viewing the spot's detail page, it shows a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
* Each review in the review list must include:
  * The reviewer's first name
  * The month and the year that the review was posted (e.g. December 2022)
  * The review comment text.
* If no reviews have been posted yet and the current user is logged-in and is NOT the owner of the spot, the reviews list is replaced with the text "Be the first to post a review!"

### Post a Review
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE NOT posted a review yet, a "Post Your Review" button shows between the rating/reviews heading and the list of reviews.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they are an owner of, the "Post Your Review" button should be hidden.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE posted a review for, the "Post Your Review" button should be hidden.
* If the current user is NOT logged-in and they are viewing a spot's detail page for a spot, the "Post Your Review" button should be hidden.
* Clicking "Post Your Review", opens a modal popup window containing the new review form.
* On the new review form, there is a title at the top with the text "How was your stay?".
* There is a comment text area with a placeholder of "Leave your review here...".
* There is a star rating input ranging from 1 to 5 stars followed by a label of "Stars".
* The submit button has the text of "Submit Your Review".
* The "Submit Your Review" button is disabled when there are fewer than 10 characters in the comment text area and when the star rating input has no stars selected.
* If a server error occurs, it shows below the title. (But that shouldn't happen under normal circumstances).
* When the review is successfully created, the newly created review shows up at the top of the reviews list.
* When the review is successfully created, the average star rating and review summary info is updated in both places.
* Closing the model resets any errors and clears all data entered. Once it reopens, it is in the default state (no errors, empty inputs, button disabled).

### Delete a Review
* On a review that the logged-in user has posted, there is a "Delete" button below the review's comment.
* On a review that the logged-in user did NOT post, the "Delete" button is hidden.
* Clicking the "Delete" button on a review opens a confirmation modal popup window that contains:
  * Title: "Confirm Delete"
  * Message: "Are you sure you want to delete this review?"
  * Red button: "Yes (Delete Review)"
  * Dark grey button: "No (Keep Review)".
* Clicking the "Delete" button on a review does not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal  deletes the review.
* After a review is deleted, it is removed from the review list in the review management page and in the spot's detail page. No refresh should be necessary.