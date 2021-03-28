## User is a class representing an IC user and some of it's functionality. 

### Every User object has:
- **objectId** - an ID (visible in the game). It can also be used for getting map info. IDs are integers, usually about 5 - 7 characters long.
- **gameVersion** - I am not entirely sure about it's purpose but it most likely means the version of the game the user has recently logged in with. It's an integer.
- **lastLogin** - date of the user's last login to the game in milliseconds.
- **maps** - the amount of maps. Shouldn't be confused with the `get_user_maps()` function.
- **name** - user's name. A string.
- **followers** - the amount of followers.
- **get_user_maps(resultsPerPage, page)** - a function returning **a list** of maps the user has. `resultsPerPage` indicated how many maps you want to get per each page while `page` specifies which page you want to get. `page` starts with 0, `resultsPerPage` starts with 1. This function is explained in the wiki page about the Map class.

***

### Apart from the User class itself there are also functions returning a User object:
- **get_user(id)** - creates a user object from just the ID. 
- **search_for_users(name)** - returns **a list** of users that match the given name.

***

### Code examples!
What if we wanted to check when a user has last logged in to the game? In that case we could use the ``lastLogin`` variable inside the User class, but first we need to somehow get User object. That's exactly when we could use the ``get_user()`` function!

```py
import intersection

# Let's say we wanted to check stats of the user with the ID of 2452411
our_user = intersection.user.get_user(2452411)

# Cool! Now we can access all the data individually from that variable
# For example:
print(our_user.name)
```
We could do the same for every single other variable except for ``get_user_maps()`` which is a function. I'll explain how it works on the wiki page of the Map class.

Now let's see how to search for users by their name!

```py
import intersection

our_user_list = intersection.user.search_for_users("Feeeeddmmmeee")
# Now our variable is a list of all the users that match the given name but that doesn't mean that out_user_list[0] is the user with exactly the same name! If we wanted to get that exact user we could use a for loop.

for user in our_user_list:
   if user.name == "Feeeeddmmmeee":
      final_user = user
      break

# Now after we got that exact user we can finally use it
print(final_user.lastLogin)
```