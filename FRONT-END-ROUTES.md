# Log-in page
## This page displays a log-in form

GET /login
* Shows user login form

# Register
## This page displays a signup form

GET /signup
POST /signup
* Logs valid users in  



# Splash page

GET /
* This page displays upcoming events and events friends are going as well as navigation to you personal profile, a place to search for other users and events



# /events

 GET /events
* Displays all upcoming PUBLIC* events  

 GET /:eventId 
* Show details about a specific event 

GET /events/add
* Renders a form to add a new event 

POST /events
* adds valid events to database

PUT /events/:eventId
* Allows users to edit events 

DELETE  /events/:eventId
* Allows authorized user to delete their event from the events page


# /rsvps
GET /rsvps/:eventId
* Displays a specific events expected participants 

GET /rsvps/:eventId/add
* Displays RSVP form that gives you the option to add interest or confirmation to and event

POST /rsvps/:eventId
* Adds valid RSVP to the database

PUT /rsvps/:eventId/edit
* Allows users to edit interest to RSVP
 
DELETE /rsvps/:eventId/delete

# /bublcat-buddies

## Lists potential friends as well as friends lis 

GET /users
* Renders a search that give user the option to ADD(POST /bublcat-budies) to their bublcat-buddies list

GET /bublcat-buddies/:userId
* Renders users individual friends list

POST /bublcat-buddies/:userId
* FOUND IN SEARCH allows users to add to specific user to bublcat buddies list 

PUT /bublcat-buddies/:userId
* Edit bublact buddies list


*** USERS CANNOT DELETE THEIR LISTS