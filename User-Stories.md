
* Feature: Landing Page (if not logged in)
  * User Stories
     * As a site visitor, I want to scroll to the next background image without stopping and see a signup window at the bottom of the page.

* Feature: Home Page (when I am logged in) - List of All Pins
  * User Stories: 
     * As an authenticated user, I want to see a list of pins with the option to save the pin to my profile or one of my boards.

* Feature: Application Header
  * User Stories: 
     * As a site visitor or authenticated user, I want to see a logo in the upper left of every page so that I know which site I'm on.
     * As a site visitor or authenticated user, when I click the logo, I want to return to the landing page.
     * As an authenticated user, when I click the logo, I want to return to the home page that has all pins.
     * As a site visitor or authenticated user, I want to see the name of the application in the browser tab so that I can quickly find this app when I have other tabs open.
     * As a site visitor, I want quick access to the "Log In" or "Sign Up" button in the upper right.
     * As an authenticated user, I want quick access to a button to open the User Menu (menu/actions are in a separate feature).


* Feature: User Menu and Log Out
  * User Stories: 
     * As an authenticated user, I want to be able to sign out from any page.
     * As an authenticated user, I want to be able to view my account information from the profile drop-down button.
     * As an authenticated user, it will redirect to the profile page when I click on the profile image/icon. 


* Feature: Log in
  * User Stories: 
     * As a site visitor (when is not signed in). I want to be able to sign in from any page.
     * As a user, I want to be able to press a single button to successfully log in to a "demo" account.
     * As an authenticated user, I want to refresh any page I'm on and stay signed in.
     * As a site visitor, if I make a mistake while logging into my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).
     * As an authenticated user, after I log in, I will be redirected to the home page that has all pins.


* Feature: Sign Up
  * User Stories: 
     * As a site visitor, I want to quickly create an account from any page.
     * As a new user, I want to be able to automatically sign in when I create a new account.
     * As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).







* Feature: View Pin Details
  * User Stories: 
     * As an authenticated user, I want to see a minimum of 1 image (preview image) on the pin's details page with:
         * Title, description of the pin
         * option to save the pin to my profile or one of my boards
         * Author name, profile picture, number of followers, follow button
         * Number of comments
         * List of comments

* Feature: View Board Details
  * User Stories: 
     * As an authenticated user, I want to see a minimum of 1 pin (preview pin) on the board's details page with:
         * Title of the board
         * Options to Edit, Delete the board
         * Board cover
         * Number of pins
         * List of pins

* Feature: Create a New Pin
  * User Stories: 
     * As an authenticated user, the create a pin page will let me drag/drop a pin image, add a pin name, and description, and create the pin.
     * As an authenticated user, I want to create a pin to include in the listings.
     * As an authenticated user, if I miss any input while creating a pin, I want useful error messages (a.k.a. validation). If the image url is not valid, a default image will be shown in the created pin. 
     * As an authenticated user, when I successfully create a pin, I want to see its details immediately.

* Feature: Manage user pins
  * User Stories: 
     * As an authenticated user, I want to be able to view the pins I created.
     * As an authenticated user, I want to be able to update a pin I created.
     * As an authenticated user, I want to be able to delete a pin I created.

* Feature: Update a Pin
  * User Stories: 
     * As an authenticated user, I want to update a pin I created with an updated name, an updated category, and an updated description.

* Feature: Delete a Pin
  * User Stories: 
     * As an authenticated user, I want to delete a pin I created.
     * As an authenticated user, I want to be prompted to confirm deleting a pin before it happens.

* Feature: Create a New Board
  * User Stories: 
     * As an authenticated user, the create a board page will let me provide a board name, and description, and create the board.
     * As an authenticated user, I want to create a board to include in the listings.
     * As an authenticated user, if I make a mistake while creating a board, I want useful error messages (a.k.a. validation).
     * As an authenticated user, when I successfully create a board, I want to see its details immediately.

* Feature: Manage user boards
  * User Stories: 
     * As an authenticated user, I want to be able to view the boards I have created in one place.
     * As an authenticated user, I want to be able to update a board I created.
     * As an authenticated user, I want to be able to delete a board I created.
     * As an authenticated user, I want to be able to view all pins I saved to my profile.

* Feature: Update a Board
  * User Stories: 
     * As an authenticated user, I want to update a board I created with an updated name and an updated description.

* Feature: Delete a Board
  * User Stories: 
     * As an authenticated user, I want to delete a board I created.
     * As an authenticated user, I want to be prompted to confirm deleting a board before it happens.

* Feature: View Profile Details
  * User Stories: 
     * As an authenticated user, I want to see the profile details page with:
         * Username, description
         * Number of followers and followings
         * Boards I created
         * Pins I created
         * Pins I saved in the profile

* Feature: Follow, Unfollow
  * User Stories: 
     * As an authenticated user, I want to be able to follow other users.
     * As an authenticated user, I want to be able to unfollow someone I followed.
     * As an authenticated user, I want to be able to see a list of my followings.
     * As an authenticated user, I want to be able to see a list of my followers.

* Feature: Save, Unsave
  * User Stories: 
     * As an authenticated user, I want to be able to save a pin.
     * As an authenticated user, I want to be able to unsave a pin I saved before.
     * As an authenticated user, I want to be able to see a list of pins saved to my profile.
