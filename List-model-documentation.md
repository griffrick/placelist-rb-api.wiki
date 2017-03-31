# List model

* title, text
* author, User object
* collaborators, array of Users
* list_type, text
_(This may eventually be associated with a Type object)_
* created_on, DateTime
* updated_on, DateTime
* subscribers, array of Users
* places, array of Places


# List API endpoints

* lists/
GET: returns all global List objects [(example)](http://placelist.pythonanywhere.com/lists/)
POST: adds a new List object

* lists/user
GET: returns all global List objects for the currently logged in user

* lists/:id
GET: returns a List object [(example)](http://placelist.pythonanywhere.com/lists/5/)
POST: adds a Place object to a List

### Requested additions to List API

* Update lists/:id
POST: updates data about a List

* Add lists/:id/places
POST: adds a Place to a list

