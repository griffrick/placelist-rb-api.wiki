This is a listing of all of the models I'm currently including in my test API instance, with the field names and their types

# Place

## Place model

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

## Place API calls


### Requested additions to Place

* tags, list of strings
(Need to return a list of all of the tags that have been added to a place. Want places to be searchable by tag.)

* lists
(Need to return a listing of all of the lists that a Place is included in)

* blurbs
(Need to return a listing of all of the blurbs that have been written about a Place)









class Placelist(models.Model):

	title = models.CharField(max_length=100)
	author = models.ForeignKey(User, related_name='collaborators')
	collaborators = models.ManyToManyField(User, related_name='author', blank=True)
	list_type = models.CharField(max_length=25, null=True)
	#locations = models.ManyToManyField(City)
	# east_bound = models.FloatField()
	# west_bound = models.FloatField()
	# north_bound = models.FloatField()
	# south_bound = models.FloatField()
	created_on = models.DateTimeField(auto_now_add=True)
	updated_on = models.DateTimeField(auto_now_add=True)
	followers = models.ManyToManyField(User, blank=True)
	places = models.ManyToManyField(Place, blank=True)

	class Meta:
		ordering=('title', 'author', 'list_type', 'created_on', 'updated_on')

	def __unicode__(self):              # __unicode__ on Python 2
		return self.title

class UserProfile(models.Model):
	# This line is required. Links UserProfile to a User model instance.
	user = models.OneToOneField(User)

	city = models.CharField(max_length=25, null=True)
	registration_date = models.DateTimeField(auto_now_add=True)
	last_active = models.DateTimeField(auto_now_add=True)
	lists = models.ManyToManyField(Placelist, blank=True, related_name="subscriptions")
	subscriptions = models.ManyToManyField(Placelist, blank=True, related_name="lists")
	# 	collaborative_lists = models.ManyToManyField(Placelist, blank=True)
	starred_places = models.ManyToManyField(Place, blank=True)

	# followers = ManyToManyField(User)

	# Override the __unicode__() method to return out something meaningful!
	def __unicode__(self):
		return self.user.username