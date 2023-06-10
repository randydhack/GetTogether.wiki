# Feature: Landing Page
## User Stories
As a site visitor, I want to see a friendly landing page explaining the features of the site, and guiding me to take the appropriate actions.

**Acceptance Criteria**
* The landing page (/) contains four sections vertically aligned.
* Section 1 has a title and intro text on the left and an infographic on the right.
* Section 2 has a subtitle and caption centered on the page.
* Section 3 has three columns each with an icon, link with an underline and pointer cursor when the mouse rolls over it, and a caption.
* Section 3's first column has a link with the text "See all groups".
* Section 3's second column has a link with the text "Find an event"
* Section 3's third column has a link with the text "Start a group" (if the user is not logged in, then this link is disabled - light grey text with no rollover or click events)
* Section 4 has a "Join Meetup" button centered horizontally.

# Feature: View List of All Groups
## User Stories
As a site visitor or authenticated user, I want to see a list of all groups.
As a site visitor or authenticated user, when viewing all of the events, I want to be able to quickly switch to view all groups.

**Acceptance Criteria**
* There must be two ways to get to the group list page: 1) On the Home page, click "See all groups" link in Section 3, or 2) On any page, open the user drop down menu and click the "View groups" menu option.
* The group list page should contain two headers: a gray header with the text of "Events" and an underlined teal header with the text of "Groups".
* The group list page should contain a caption of "Groups in Meetup".
* The group list page should contain a list of all the groups.
* Each item in the list of groups should contain: Thumbnail image, name, location, description , number of events followed by the label "events", and a text of "Public" or "Private"
* There should be a centered dot (·) between the number of events and the "Public"/"Private" text
* Each item in the list of groups should have a pointer cursor on rollover anywhere on the list item.
* A horizontal line should be between each of the items in the group list.

# Feature: View Group Details
## User Stories
As a site visitor or authenticated user, I want to click anywhere on a group item in the list to see more details about the group.

As a site visitor or authenticated user, I want the group details to start with a large view of the image, the group's name, location, number of events, Public/Private indicator, and the first and last name of the user who organized the group (that is, created it).

As a site visitor or authenticated user, I want to see additional details for a group, including the organizer's first and last name, and the description under the heading "What we're about".

As a site visitor or authenticated user, when viewing the details of a group, I want to quickly jump back to the list of all groups (e.g. breadcrumb link).

NOTES:
The events list for a group will be covered in another feature.
"Join this group" action is out of the scope of the MVP.
"Update" action will be covered in another feature.
"Delete" action will be covered in another feature.

**Acceptance Criteria**
* If the user click anywhere on a group item in the group list page, the user should be navigated to the group's detail page.
* A group's details page should include: Breadcrumb link to return to the groups list, the group's image, name, location, number of events, the event type ("Public"/"Private"), the organizer, a "Join this group" button (red background), a "What we're about" heading, the group's description, and a list of all the group's events
* There should be a centered dot (·) between the number of events and the event type ("Public"/"Private")
* The organizer on the group details page should be a label of "Organized by:" followed by the first and last name of the user who created the group.
* On the group details page, if the current user is logged-in but did NOT create the group, there should be a red "Join this group" button.
* On the group details page, if the current user is NOT logged-in, the "Join the group" button should be hidden.
* On the group details page, if the current user is logged-in and is the group's creator, the "Join the group" button should be hidden.
* When the "Join the group" button is clicked, it should open an alert with the text "Feature coming soon".
* On the group details page, if the current user is logged-in and and created the group, there should be a "Create event" button, "Update" and "Delete" dark grey buttons.

# Feature: View Events for a Group
## User Stories
As a site visitor or authenticated user, when viewing the details of a group, I want to see a list of events for that group sorted by event date with the newest at the top and oldest at the bottom.

**Acceptance Criteria**
* The list of events on the group details page should begin with an "Events" heading followed by the number of total events for that group in parentheses.
* The list of events on the group details page should be ordered by date of the event with the most upcoming events at the top. However, past events (events that have already happened), should be always be at the bottom of the list.
* Each item in the list of events contains: Thumbnail image on the left of the date/time, start date, start time, title, and location of the event
* There should be a centered dot (·) between the start date, and start time of the event
* Each item in the list of events contains: Description below the thumbnail image of the event
* Each item in the list of events should have a pointer cursor on rollover anywhere on the list item.

# Feature: View Event Details
## User Stories
As a site visitor or authenticated user, when I click any event list item, I want to see the details of that event.

As a site visitor or authenticated user, when viewing the details for an event, I want to see key information about the group as well.

As a site visitor or authenticated user, when viewing the details of an event, I want to quickly jump back to the list of all events (e.g. breadcrumb link).

**Acceptance Criteria**
* If the user click anywhere on an event item in the group list page, the user should be navigated to the event's detail page.
* A event's details page should include: Breadcrumb link to return to the event list page (not the group's detail page), the event's name, the host of the event, image, event info box, and group info box.
* The event info box should include: Clock icon with "START" and "END" labels, the associated dates & times, Money icon followed by price (with a dollar sign) or "FREE" (if the price is zero), a Map pin icon followed by "In person" or "Online", a "Description" heading, and the event's description
* There should be a centered dot (·) between the start date and time and between the end date and time
* The host on the event details page should be a label of "Hosted by:" followed by the first and last name of the user who created the event.
* On the event details page, if the current user is logged-in and and created the event, there should be "Update" and "Delete" dark grey buttons.

# Feature: View List of All Events
## User Stories
As a site visitor or authenticated user, I want to view a list of all events.

As a site visitor or authenticated user, when viewing all groups, I want to quickly switch to view all events.

**Acceptance Criteria**
* There must be two ways to get to the event list page: 1) On the Home page, click "Find an event" link in Section 3, or 2) On any page, open the user drop down menu and click the "View events" menu option.
* The event list page should contain two headers: an underlined teal header with the text of "Events" and a gray header with the text of "Groups".
* The event list page should contain a caption of "Events in Meetup".
* Content of each event list item is the same as on the group details page (see "View Events for a Group").
* Each item in the list of groups should have a pointer cursor on rollover anywhere on the list item.
* A horizontal line should be between each of the items in the event list.
* The list of events on the event list page should be ordered by date of the event with the most upcoming events at the top. However, past events (events that have already happened), should be always be at the bottom of the list.

# Feature: Create a Group
## User Stories
As an authenticated user, I want to create a new group.

As an authenticated user, when I successfully create a group, I want to see that group's details automatically.

**Acceptance Criteria**
* The navigation bar should have a "Start a new group" link to the left of the user menu button when the current user is logged-in
* If the user clicks anywhere on the "Start a new group" link in Section 3 of the landing page or in the navigation bar, they will be navigated to the create group form page with four sections.
* The create group form page should have a title of "Start a New Group".
* The first section should include: a heading of "Set your group's location", a caption of "Meetup groups meet locally, in person, and online. We'll connect you with people in your area.", and a text input with a placeholder of "City, STATE".
* The second section should include: a heading of "What will your group's name be?", a caption of "Choose a name that will give people a clear idea of what the group is about. Feel free to get creative! You can edit this later if you change your mind.", and a text input with a placeholder of "What is your group name?".
* The third section should include: a heading of "Describe the purpose of your group.", a caption of "People will see this when we promote your group, but you'll be able to add to it later, too. 1. What's the purpose of the group? 2. Who should join? 3. What will you do at your events?", and a text area with a placeholder of "Please write at least 30 characters".
* The fourth section should include: a select input with a label of "Is this an in-person or online group?" and options of "In Person" and "Online", a select input with a label of "Is this group private or public?" and options of "Private" and "Public", and a text input with a label of "Please add an image URL for your group below:" and a placeholder of "Image Url".
* The submit button should have the text of "Create Group
* Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Name is required", etc.), a Description Min Length: "Description needs 30 or more characters".
* When a group is successfully created, the user should automatically be navigated to the new group's detail page.
* Navigating away and back to the create group form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

# Feature: Create an Event
## User Stories
As an authenticated user, when I click "Create event", I want to fill out a form to create a new event for the group.

**Acceptance Criteria**
* If the "Create event" button on the group details page is clicked, the user should be navigated to the create event form page.
* The create event form page should contain: Title: "Create a new event for " where <group name> is replaced with the name of the group that the event is being created for.
* The create event form page should have a text input with a label of "What is the name of your event?" and a placeholder of "Event Name"
* The create event form page should have a select input with a label of "Is this an in-person or online event?" and options of "In person" and "Online"
* The create event form page should have a select input with a label of "Is this event private or public?" and options of "Private" and "Public"
* The create event form page should have a number input with a label of "What is the price for your event?" and a placeholder of "0"
* The create event form page should have a text input with a label of "When does your event start?" and a placeholder of "MM/DD/YYYY, HH/mm AM"
* The create event form page should have a text input with a label of "When does your event end?" and a placeholder of "MM/DD/YYYY, HH/mm PM"
* The create event form page should have a text input with a label of "Please add an image url for your event below:" and a placeholder of "Image URL"
* The create event form page should have a description text area with a label of "Please describe your event" and a placeholder of "Please include at least 30 characters."
* The submit button should have the text of "Create Event".
* Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Name is required", etc.), a Description Min Length: "Description needs 30 or more characters".
* When an event is successfully created, the user should automatically be navigated to the new event's detail page.
* Navigating away and back to the create event form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

# Feature: Update a Group
## User Stories
As an authenticated user, I want to update a group I created.

NOTE:
The image update on a group is not required for MVP.

**Acceptance Criteria**
* Clicking "Update" on the group's detail page navigates the user to the update group form which looks like the same as the create a new group form, but pre-populated with the values stored in the database for that group, the title changed to "Update your Group", and with a submit button text of "Update Group". Image URL input on the update group form is optional for MVP.
* Navigating to the update group form as a user who is logged-in but does not own the group or as a user who is not logged-in will not show the update group form and automatically navigate the user to the landing page.
* When the update form submission is successful, the user is navigated to the updated group's details page.
* The updated group's detail page should display the updated information. No refresh should be necessary.

# Feature: Delete a Group
## User Stories
As an authenticated user, I want to delete a group I created.

As an authenticated user, I want to be prompted to confirm deleting a group before it happens.

**Acceptance Criteria**
* Clicking the "Delete" button on a group's details page will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this group?", a Red button: "Yes (Delete Group)", and a Dark grey button: "No (Keep Group)".
* Clicking the "Delete" button on the group's detail page should not delete the group. Clicking the "Yes (Delete Group)" button in the confirmation modal should delete the group.
* After a group is deleted, it should be removed from the group list in the group list page. No refresh should be necessary.
* After a group is deleted, the user should automatically be navigated to the group list page.

# Feature: Delete an Event
## User Stories
As an authenticated user, I want to delete an event I created.

As an authenticated user, I want to be prompted to confirm deleting an event before it happens.

**Acceptance Criteria**
* Clicking the "Delete" button on an event's details page will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this event?", a Red button: "Yes (Delete Event)", and a Dark grey button: "No (Keep Event)".
* Clicking the "Delete" button on the event's detail page should not delete the event. Clicking the "Yes (Delete Event)" button in the confirmation modal should delete the event.
* After an event is deleted, it should be removed from the event list in the group's detail page and in the event list page. No refresh should be necessary.
* After an event is deleted, the user should automatically be navigated to the group details page for the group associated with the deleted event.