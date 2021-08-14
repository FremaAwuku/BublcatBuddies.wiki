# Events 

## Anyone can see the splash page .

### "As a UNREGISTERED/UNAUTHORIZED USER, I want to BE ABLE TO SEE ALL AVAILABLE restaurantS ".
> ROUTE (“/”)

## Anyone can see all UPCOMING events 
### "As a UNREGISTERED/UNAUTHORIZED USER, I want to SEE ALL AVAILABLE events 	
> ROUTE (“/events”)
	* anyone can do more research about a specific event

## Anyone can see all events (Past and Upcoming) 
### "As a REGISTERED/AUTHORIZED USER, I want to SEE A SPECIFIC event
 > ROUTE (“/events/eventId:”)
	* anyone can do more research about a specific event

## Registered users can add events to the splash page or private page.
### "As a REGISTERED USER, I want to   BE ABLE TO CREATE new events ".
> ROUTE (“/events/add”)
* Allows users to add events that aren’t listed in database

## Registered users can edit THEIR events o render on splash page
### "As a REGISTERED USER, I want to   BE ABLE TO EDIT  my posted event ON my individual events page ".

> ROUTE (“/events/:eventId/edit”)
* Allows users to edit events listed in the database


## Registered users can delete unlisted restaurants.
### "As a REGISTERED USER, I want to  BE ABLE TO DELETE events ON my individual events page ".
> ROUTE (“/events/:eventId/delete”)
* Allows users to delete events listed in database

# RSVP 

## Logged in users can show interest in an event .
### "As a user, I want to show interest in a specific to let my friends know which event i’m interested attending

> ROUTE (“/events/:eventId/rsvp”)
* CHECK BOX INTEREST
 
## Logged in users can update their interest to an RSVP to events  .
### "As a user, I want to RSVP to a specific event to let my friends know which events i'm going to as well as keep track of past and upcoming events

> ROUTE (“/events/:eventId/rsvp”)

## Logged in users can unRSVP to event.
### "As a user, I want to unRSVP from a specific event , and show that I am no longer attending that event

> ROUTE (“/events/:eventId/remove-rsvp”)

# TO BE COMPLETED..