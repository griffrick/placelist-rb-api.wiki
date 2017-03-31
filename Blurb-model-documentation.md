# Blurb model

* user, User object
* date_created, DateTime
* place, Place object
* list, Placelist object
* blurb_content, Text
* validated, Boolean

# Blurb API endpoints

blurbs/

**GET:** returns all global Blurb objects 

**POST:** creates a Blurb object

**PUT:** updates a Blurb object


blurbs/pending

**GET:** returns all global Blurb objects where validated=false
