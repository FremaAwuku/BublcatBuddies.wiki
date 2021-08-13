# Events 

##Anyone can see the splash page .

###"As a UNREGISTERED/UNAUTHORIZED USER, I want to BE ABLE TO SEE ALL AVAILABLE restaurantS ".
	* ROUTE (“/”)

##Anyone can see all UPCOMING events 
###"As a UNREGISTERED/UNAUTHORIZED USER, I want to SEE ALL AVAILABLE events 	
* ROUTE (“/events”)
	* anyone can do more research about a specific event
##Anyone can see all events (Past and Upcoming) 
###"As a REGISTERED/AUTHORIZED USER, I want to SEE A SPECIFIC event
 	* ROUTE (“/events/eventId:”)
	* anyone can do more research about a specific event

##Registered users can add events to the splash page or private page.
###"As a REGISTERED USER, I want to   BE ABLE TO CREATE new events ".
* ROUTE (“/events/add”)
* Allows users to add events that aren’t listed in database

##Registered users can edit THEIR events o render on splash page
###"As a REGISTERED USER, I want to   BE ABLE TO EDIT  my posted event ON my individual events page ".

* ROUTE (“/events/:eventId/edit”)
* Allows users to edit events listed in the database


##Registered users can delete unlisted restaurants.
###"As a REGISTERED USER, I want to  BE ABLE TO DELETE events ON my individual events page ".
* ROUTE (“/events/:eventId/delete”)
* Allows users to delete events listed in database

# TO BE COMPLETED..