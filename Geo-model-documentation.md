# City model

* name, Text
* places, array of Place objects
* lists, array of Placelist objects
* neighborhoods, array of child Neighborhood objects
* centroid, geoJSON
* polygon, geoJSON

## Neighborhood child model

* city, City object
* places, array of Place objects
* lists, array of Placelist objects
* neighborhoods, array of child Neighborhood objects
* centroid, geoJSON
* polygon, geoJSON

# City API endpoints

cities/

**GET:** returns all global City objects 

cities/:id

**GET:** returns a City object, it's polygon as a geoJSON and an array of all of the Neighborhood child objects

cities/:id/lists

**GET:** returns all of the Placelist objects associated with a City (Many-To-Many relationship)

cities/:id/places

**GET:** returns all of the Place objects associated with a City (One-To-Many relationship)

cities/:id/neighborhood/:id

**GET:** returns the neighborhood and all of the Place and Placelist objects associated with it