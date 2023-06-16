# 0. App Default Features 

### * On every page of the site, the home button is on the top left of the page
### * On every page of the site, the browser tab shows the app name and fav icon
### * On every page, clicking the home link returns the user to the home page
### * Parts that do not have a corresponding uploaded image should have a placeholder depending on their part type.

# 1. Keeb Builds

## Create

### * A logged out user is not able to see the "Create Keeb" button until they are authenticated by signing in.
### * An authenticated user is required for a successful response
### * After clicking the "Create Keeb", the user is navigated to a blank form that allows the user to input data for their new build
### * On the Create a Keeb form, there should be a header of "Craft your Dream Keeb!" 
### * There should be a dropdown menu for existing parts in the app that a user can pick from for each part in their keeb.
### * There should be sections for: case, size, keycaps, switches, stabilizers and pcb. These are the main input types that allow for a user to customize what their keeb is going to be composed of.
### * Below the parts section, there should be a small text area where a user can explain some details/description on their newly created build and also a section to optionally add a photo of the build.
### * There should be a "Create Your Keeb" Button at the bottom of the form.
### * Any Validation messages must show at the top of each section when a user incorrectly submits data.
### * When a user successfully submits their build, they are automatically navigated to the new keeb build's page.
### * Navigating away and back to the "Create a Keeb" form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs).

## Read

### * On the keeb build's detail page, there should be a section for a build img, build name, parts section that shows all the parts for that keyboard, the user's name that created the build, a description for that build and a comments section.
### * On the landing page, it should be a list of all the keeb builds in a grid that show all the builds in the app
### * On the user page, there should be a section where a user can see their existing keeb builds in the database
### * Each build tile should have a picture of the keeb with the build name below it and the user/builder's username below that.
### * Clicking on the build tile should navigate a user to that build's detail page

## Update

### * In the user page, there should be a builds section where it lists all the user's existing builds that they created. there should be an update button below each build tile that navigates a user to the update a keeb build page.
### * The update form should be pre-populated with values existing from the selected build and the user can change the name, parts and description for that build.
### * There should also be a section for the user to update an image of their build.
### * When the user successfully updates their build after pressing the update button, they are automatically navigated to the updated build's page
### * Any Validation messages must show at the top of each section when a user incorrectly submits data.

## Delete

### * In the user page, there should be a delete button below a user owned build tile that opens a pop-up modal for deleting a build
### * The pop-up modal should contain a title: "Delete your Keeb?", with a message "Are you sure you want to delete this keeb?" and a button with the text "Yes" and another button "No". Clicking "No" should close the modal.
### * After a build is deleted, it should be removed from the keeb build list and also from the favorites if it was included in a favorites. No refresh should be needed to see changes in the build tiles. 

# 2. Parts

## Create

### * A logged out user is not able to see the "Add Parts" button until they are authenticated by signing in.
### * An authenticated user is required for a successful response
### * A user that does not have existing parts should see a message of "You have not created any parts yet!" with a button with the text "Add Parts" below it. If the user does own existing parts, the initial message should not be visible.
### * After clicking the "Add Parts", the user should see a pop-up modal that allows a user to add parts to the app
### * On the Add Parts form, there should be a header of "Add A Part" 
### * Below the main header, there should be a message "What type of part are you adding?"
### * There should be a dropdown menu of all the available types of parts in the app and the user must choose a type to upload a new part
### * There should be sections in the form that correspond to the name of the part, an image of the part, and a description for that part.
### * Any Validation messages must show at the top of each section when a user incorrectly submits data.
### * When a user successfully submits their part, the pop-up modal should close and they should see their newly created part in the parts list. Pressing the close button without submitting a part closes the modal.
### * Navigating away and back to the pop-up modal resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs).

## Read

### * There should be a button named "Keeb Parts" in the user page that navigates a user to the parts section that contains their created parts.
### * Pressing a created part from the parts section should open a modal that displays information for that keeb part such as its type, name and description.
### * There should also be a section from the landing page called "Check out the Parts!" that navigates a user to a page that includes all the existing parts in the app.
### * The user should be able to press a filter button that modifies the entire list of parts to that specific type of keeb part. Pressing the keeb part in that list should open a modal that shows information for that keeb part.
### * The modal should include the part's type, name, and a description of what that part is.
### * There should be a grid tile list of all the existing parts that the user created with an image of the part, the part name, a description and also the part type.
### * Each part should also have an update and a delete button below their respective tile.

## Update

### * Pressing the update button below the part tile in the "Keeb Parts" section should open a pop-up modal with the text "Edit your Part" and it should be similar to the Create A Part modal except with pre-existing values in the input fields.
### * Any Validation messages must show at the top of each section when a user incorrectly submits data.
### * When a user successfully submits their edits, the pop-up modal should close and they should see their newly updated part in the parts list. Pressing the close button without editing a part closes the modal and the part's previous details should remain the same.

## Delete

### * Pressing the delete button should open a confirmational pop-up modal with the text "Are you sure you want to delete this keeb part?" with a yes and a no button below it.
### * Pressing the cancel button closes the modal and the part is not deleted.
### * Pressing the yes button deletes the part and no refresh should be necessary to see the changes.
### * After a part is deleted, it should be removed from the parts tile and no refresh should be necessary.

# 3. Comments

## Create

### * In the keeb build page, users should be able to click a "Comment" button that opens a pop-up modal with the message "What do you think about this keeb?", a text field that allows a user to type their comment and a submit button.
### * Clicking outside of the modal window will close the pop-up modal and any text inputted should be reset if the submit button was not pressed.
### * After pressing the submit button, the user should see the their newly created comment without requiring a refresh.

## Read

### * Users should be able to see existing comments in a comments section for keeb builds and an added delete comment button below their comment if they created that comment.
### * Users should not be able to see the delete button for comments that they did not create.
### * An authenticated user should be required to see the add a comment button.

## Delete

### * Only the owner of the comment and the owner of the song is authorized to delete comment.
### * Below a comment, if a user owns that comment there should be a delete comment button that opens up a confirmation modal.
### * The modal should have a text of "Are you sure you want to delete this comment?" with a Yes or No button that allows a user to either delete the 
comment or to exit the modal.
### * After deleting the comment, the user should be able to see changes in the song comments section without the need for a refresh.

# 4. Favorites

## Create

### * In the keeb build detail page, users should be able to create a new favorites list through a "Add to Favorites!" button.
### * Clicking the "Add to Favorites" button should open a pop-up modal that shows either a dropdown menu of existing favorite lists that the user created, or if they want to create an entirely new favorites list there should be a section that allows a user to start a new favorites list from that keeb build.
### * Users that do not have an existing favorites list should see a "You don't have any favorites yet!" with a name input form that allows the user to add that selected keeb build into a newly created favorites list.
### * Upon successfully creating a new favorites list, the pop-up modal should automatically close and the user should remain in that keeb build's page.
### * Clicking outside of the modal should close the modal and the user should still be in that keeb build's page and no build should be made.

## Read

### * In the user page, there should be a button that navigates a user to a favorites list page that features their list of favorites in a grid tile. Each grid should have a tile for that list of favorites and also a thumbnail image for top-most build in that list.
### * Clicking the favorites list should open a modal that shows a list of the keeb builds in that list and also clicking the image for each keeb build should navigate the user to that particular keeb build page.

## Update

### * In the favorites list page, each favorite list should have an update button below its tile that opens an edit modal that has the text "Edit your Favorites!" and shows a grid tile of all the keeb builds in that list.
### * In the popup modal, there should be a section for editing the name of the list and also a delete button under each keeb build tile.
### * There should be a close button that closes the modal and no changes should be made if the user did not update their list.
### * Pressing the delete button on a favorites list should update that favorite list's keeb builds and should update without refreshing.

## Delete

### * In the favorites list page, each favorite list should have a delete button below its tile that opens a confirmational pop-up modal that has the text "Delete this list?" with the text yes and no.
### * Pressing yes should delete that selected list from the favorites list and the user should be navigated back to their favorite list page and see the changes without refreshing.
### * Pressing no should close the modal and no changes should have been made to that particular list.