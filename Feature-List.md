# Feature 1: Spots

   - Create:

     - Create a spot to host with relevant details and a preview image
     - Provide error handling by presenting to the user an intuitive message.

   - Read:

     - Provide routes for users where they can view listings and individual listings.
     - Allows users that aren't logged in to still view the site. 

   - Update:

     - Provides a form for the user to update an existing spot.
     - Provides error handling similar to when a spot is first hosted. 

   - Delete:

     - Delete an existing spot. 
     - Prevents a user from being able to delete a spot if the user is not the owner.

# Feature 2: Reviews

   - Create:

     - Create a review to a spot that the user did not host.
     - Prevent user from leaving a review for a spot they already reviewed.
     - Provide error messages intuitive to the user when form requirements are not met. 

   - Read:

     - Allows all users to view reviews for a spot.

   - Update:

     - Provides the user with ability to edit their existing review.
     - Provides error handling similar to when a review is first created. 

   - Delete:

     - Delete an existing review. 
     - Prevents a user from being able to delete a review if the user is not the owner.

# Feature 3: Bookings

   - Create:

     - Create a booking for a specified date in the future that is already not booked.

   - Read:

     - Allows users to see their current bookings.
     - Allows users to see all the booking dates for a current spot.

   - Delete:

     - Delete an existing booking. 

# Feature 4: Geolocation

     - Uses Google Geo API and Google Maps to show general location of the current spot.

# Feature 5: Search

     - Filters PostgreSQL database based on user input and returns data within a search dropdown.
  