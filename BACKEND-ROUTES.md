# API ROUTES 


## /events 

Logged in users can add/edit/delete friends from their lists.The user can update or delete them with visible confirmation without causing a refresh/redirect.

> GET api/events 
* gets all events
 
> GET api/events/:eventId
* gets specific events 

> POST api/events
* create a new event 
 
> PATCH api/events/:eventId
* edit a particular event 

> DELETE api/events/:eventId
* delete a particular event

 
## /rsvp

Logged in users edit CONFIRMATION OR INTEREST, delete and add to their rsvp to a specific event. The user can update or delete them with visible confirmation without causing a refresh/redirect..

> GET api/rsvps/:eventId 
* gets all rsvps for a specific Id

> POST api/rsvps/:eventId
* add rsvp to a specific event


> PATCH api/rsvps/:eventId
* edit rsvp to a certain event 


> DELETE api/rsvp/:eventId 
* delete rsvp from a certain event 



 
## /bublcat-buddies

Logged in users can add/edit/delete friends from their lists.The user can update or delete them with visible confirmation without causing a refresh/redirect.
 
> GET api/bublcat_buddies/:userId
* get a users specific list of bublcat buddies 

> POST api/bublcat-buddies/:userId
* add buddies to a specific users list  

> PUT api/bublcat-buddies/:userId
* edit specific users bublcat buddies list

> DELETE api/bublcat-buddies/:userId
* delete  specific users bublcat buddies list

## /users 

> GET api/users
* displays all users in bublcat 