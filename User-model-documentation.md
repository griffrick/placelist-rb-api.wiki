# User model

* username, text
* email
* home_city, text
_(Nullable. This will eventually be a City object)
* registration_date, DateTime
* last_active, DateTime
* lists, array of Lists

### Requested additions to User model

* subscriptions, array of Lists
* collaborative_lists, array of Lists
* saved_places, array of Places

* blurbs
(Need to return an array of all of the Blurbs that the user has written)

# User API endpoints

### users/

GET: returns all global User objects 

### register/

POST: creates a new User

### user/:id

GET: returns a User object **and** all of the Lists that user is the author or collaborator on


## Requested additions to User API

### user/:id/places

GET: returns all of the Places that a user has starred

### user/:id/blurbs

GET: returns all of the Blurbs that a user has created