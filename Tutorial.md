# Introduction

This document tries to show some basic usage of flickr_api.

# Getting Started

To use the [Flickr API](https://www.flickr.com/services/api/), you will need:

* a *Flickr account*;
* an *API key*, and;
* a *secret key*

To retrieve the necessary keys, refer to the [Flickr instructions](https://www.flickr.com/services/api/keys)

*flickr_api* provides two ways to use the keys within your application:

1. Set the key information using the `set_keys` function.

```python
import flickr_api
flickr_api.set_keys(api_key = 'my_api_key', api_secret = 'my_secret')
```

or...

2. Create a `flickr_keys.py` settings module within the `flickr_api` directory or available from your `PYTHON_PATH`. It should look like:

```python
API_KEY =  'my_api_key'
API_SECRET = 'my_secret'
```

After this, you will be able to use the Flickr API for anything that does not require user authentication.

## Authentication

If your application needs to modify data or to access non-public material, it will require an authentication token. The `AuthHandler` object is designed to deal with the authentication process.

To get an authentication token, the `AuthHandler` will ask an authorisation request. It will then provide an URL at which the user should be redirected so he can grant the required permissions. At the end of the authorisation process, a verifier code will be provided. This code must be given to the `AuthHandler` object which will then be able to get the authentication token.

Here is the simplest recipe for getting an authentication token.

1. Perform the following steps in a Python interpretter:
```python
>>> import flickr_api
>>> a = flickr_api.auth.AuthHandler() # creates a new AuthHandler object
>>> perms = "read" # set the required permissions
>>> url = a.get_authorization_url(perms)
>>> print url # this is the url we need!
```

2. Copy the printed URL into a web browser and, if prompted, login to Flickr and accept any requested permissions. You will be redirected to an XML page.

Locate the `oauth_verifier` tag. The content of this tag is the verifier that needs to be given to the AuthHandler.

3. Copy the `oauth_verifier` tag into the set_verifier function and run the following lines in a Python interpretter:

```python
>>> a.set_verifier("the verifier code") # copy your oauth_verifier tag here!
>>> flickr_api.set_auth_handler(a) # set the AuthHandler for the session
```

At this point, your session should be authorised! To save having to do this process again, save the authorisation details to a file for later use:

```python
>>> a.save(filename)
```

Next time you want to access your account you just need to reload it:

```python
>>> flickr_api.set_auth_handler(filename)
```

*Finally*, your application code might look something like this:
```python
flickr.set_keys(api_key="YOUR_API_KEY",
                api_secret="YOUR_SECRET_KEY") # not this line if you store these details in flickr_keys.py
flickr.set_auth_handler(".auth.txt") # or whatever you save your auth file as
```

### Permission request callback URL
 
Note that the URL you are redirected to after you have successfully granted the permissions (step 2) is called the "callback" URL. The XML page you have seen corresponds to the default callback URL. Within a web application, you are supposed to redirect the user to Flickr for the authorisation process. Once it is completed you would like the user to be redirected to a URL on your own website which will read automatically the verifier code in the query part of the URL. This can be done through the "callback" argument of the `AuthHandler` constructor. In this case, you will want to replace the second line above by something like:

```python
a = flickr_api.auth.AuthHandler(callback = "http://www.mysite.com/get_verifier/")
```

# Direct API methods calls

You can access the Flickr API in two different ways. The first one directly calls the API methods with a syntax close to the one that you will find within Flickr's official API documentation.

The answers are XML strings or JSON strings and you will have to parse them yourself. This method is recommended for experimented users only. For other users please refer to the Object Oriented API.

Here is an example of method call:
```python
>>> from flickr_api.api import flickr
>>> print flickr.reflection.getMethodInfo(method_name = "flickr.photos.getInfo")
```
```xml
<?xml version="1.0" encoding="utf-8" ?>
<rsp stat="ok">
<method name="flickr.photos.getInfo" needslogin="0" needssigning="0" requiredperms="0">
	<description>Get information about a photo. The calling user must have permission to view the photo.</description>
	<response>...</response>
	<explanation>...</explanation>
</method>
<arguments>
	<argument name="api_key" optional="0">Your API application key. &lt;a href=&quot;/services/api/misc.api_keys.html&quot;&gt;See here&lt;/a&gt; for more details.</argument>
        ...
</arguments>
<errors>
	<error code="1" message="Photo not found.">The photo id was either invalid or was for a photo not viewable by the calling user.</error>
	...
</errors>
</rsp>
```

# Object Oriented interface usage
## Retrieving a user

To have direct access to user you have 3 methods:

1. by username
```python
>>> user = flickr_api.Person.findByUserName(username)
```
2. by email
```python
>>> user = flickr_api.Person.findByEmail(email)
```
3. If an authentication handlier is set, you can retrieve the authenticated user with  :
```python
>>> user = flickr_api.test.login()
```

## Managing Photos

 * Get photos from a user
```python
>>> photos = user.getPhotos()       # if authenticated
>>> photos = user.getPublicPhotos() # otherwise
```
Some information about the response from the server, e.g. pagination information, is available in the `info` attribute of the `photos` list:
```python
>>> print photos.info.pages # the number of available pages of results
>>> print photos.info.page  # the current page number
>>> print photos.info.total # total number of photos
```
 * Download a photo 
```python
>>> p.save(filename, size_label = 'Medium 640') # downloading the photo file
```
 * Upload a photo
In the simplest case, you simply need to provide the path to the file and the title:
```python
>>> flickr_api.upload(photo_file = "path_to_the_photo_file", title = "My title")
```
You can also directly provide a file-like object using the `photo_file_data` argument.
For instance you can upload an image from a URL using:

```python
>>> import urllib
>>> URL = "the url to the image"
>>> filehandler = urllib.urlopen(URL)
>>> flickr_api.upload(photo_file = "some file name", title = "My title", photo_file_data=filehandler)
```

Or if the you've generated the image data by any another way:

```python
>>> from StringIO import StringIO
>>> filehandler = StringIO(image_data)
>>> flickr_api.upload(photo_file = "some file name", title = "My title", photo_file_data=filehandler)
```

 * Add/Delete a comment
```python
>>> comment = photo.addComment(comment_text = "A comment") # adding a comment
>>> comment.delete() # deleting the comment
```
 * Retrieve the comments
```python
>>> comments = photo.getComments()
>>> for comment in comments : print comment.text
```
 * Walking through search results

Results returned by Flickr may be paginated. Pages can usually be dealt with using the ``page`` and ``per_page`` arguments. However, to avoid having to deal with pages manually, the Walker object exists:
```python
w = Walker(Photo.search, tags="animals")
for photo in w:
    print photo.title
```

## Managing Photosets (aka Albums)
 * Get the photosets of a user
```python
>>> photosets = user.getPhotosets()
```
 * Create a photoset
```python
>>> photoset = flickr_api.Photoset.create(title = "The title of the photoset", primary_photo = cover_photo)
```
 * Delete a photoset
```python
>>> photoset.delete()
```
 * Get the photos of a photoset
```python
>>> photos = photoset.getPhotos()
```
 * Add a photo to a set
```python
>>> photoset.addPhoto(photo = a_photo)
```
 * Add a comment to a photoset
```python
>>> photoset.addComment(comment_text = "the text of the comment...")
```
## Cache

It is possible to cache frequent request to avoid repeated access to Flickr site:
```python
import flickr_api
flickr_api.enable_cache()
```

You can also provide customized cache object:
```python
import flickr_api
from flickr_api.cache import SimpleCache
flickr_api.enable_cache(SimpleCache(timeout = 300,max_entries = 10)
```

The code for caching comes from the Stuvel's Python API. It should then be compliant with Django caching system.

```python
import flickr_api
from django.core.cache import cache
flickr_api.enable_cache(cache)
```

To disable the caching system:
```python
flickr_api.disable_cache()
```