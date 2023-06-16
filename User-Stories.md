# 0. App Header 

### * On every page of the site, the home button is on the top left of the page
### * On every page of the site, the browser tab shows the app name and fav icon
### * On every page, clicking the home link returns the user to the home page

# 1. Keeb Builds

## Create

### * A logged out user is not able to see the "Create Keeb" button until they are authenticated by signing in.
### * An authenticated user is required for a successful response
### * After clicking the "Create Keeb", the user is navigated to a blank form that allows the user to input data for their new build
### * On the Create a Keeb form, there should be a header of "Craft your Dream Keeb!" 
### * There should be a dropdown menu for existing parts in the app that a user can pick from for each part in their keeb.
### * There should be sections for: case, size, keycaps, switches, stabilizers and pcb. These are the main input types that allow for a user to customize what their keeb is going to be composed of.
### * Below the parts section, there should be a small text area where a user can explain some details/description on their newly created build.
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
### * The update form should be pre-populated with values existing from the selected build and the user can change the name, parts and dsecription for that build.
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

### *

## Read

### *

## Update

### *

## Delete

### *

# 4. Favorites

## Create

### *

## Read

### *

## Update

### *

## Delete

### *