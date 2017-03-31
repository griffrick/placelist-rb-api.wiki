# Place model

* name, text
* place_type, text
_(This will eventually be either be an array of types, or a link to a PlaceType model)_
* city, text
_(This will eventually be a One-to-Many relationship with a City object)_
* neighborhood, text
_(This may eventually be a One-to-Many relationship with a City object)_
* street_address, text
* url, text
* photoUrl, text
* state, text
* zip_code, **text**
* lon, float
* lat, float

### Requested additions to Place model

* tags, list of strings
(Need to return a list of all of the tags that have been added to a place. Want places to be searchable by tag.)

* lists
(Need to return a list of all of the lists that a Place is included in)

* blurbs
(Need to return a list of all of the blurbs that have been written about a Place)

# Place API endpoints

### places/

GET: returns all global Place objects 

POST: adds a new Place object, if no Place exists with that name and location. **If this place already exists in DB, treat this as a PUT request**

### places/:id

GET: returns a Place object [(example)](http://placelist.pythonanywhere.com/places/42/)

POST: updates a Place object

## Requested additions to Place API

### places/pending
GET: returns all Place objects that have fields that are currently null [(example)](http://placelist.pythonanywhere.com/places/pending/)

### Update to /places/:id
GET: return all Placelists, Blurbs and Tags associated with a single place as well as all current Place data

### places/:id/users
GET: return all Users who have saved the particular place