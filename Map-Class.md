## Now when we have learnt how to use the User class we can move to the Map class which is slightly more complicated.

### Every Map object has:
- **name** - the map's (not the author's) name.
- **desc** - map's description.
- **gameModeGroup** - although the in-game modes are: simulation, traffic controller and miscellaneous this variable has to be an integer.
- **fileName** - the name of the map's file. You won't be using this one.
- **fileExt** - the extension of the file. Maps have the extension "trzmap".
- **author** - author's ID.
- **created** - date in milliseconds.
- **updated** - date of the last update (in milliseconds).
- **gameVersion** - version of the game that was used in the map? I'm not sure.
- **votesUp** - likes, upvotes, updoots. Call them whatever you want.
- **votesDown** - opposite of `votesUp`, dislikes, downvotes.
- **highScore** - map's highscore. Yes, simulation maps have all these parameters too.
- **highScoreUser** - ID of the user who has achieved the highest score.
- **fullyUploaded** - a boolean value indicating whether the map was fully uploaded or not.
- **mapVersion** - version of the map.
- **targetScore** - used only in TC maps but is present in simulation.
- **favorites** - the amount of hearts on a map.
- **deleted** - Indicates if the map is deleted or not. However you can't see deleted maps (bool).
- **objectId** - MAP'S ID (not author's).
- **authorName** - name of the author.
- **is_in_trending(time, trendsystem)** - a function. Returns a bool. True if the map is currently in that trending category, False if it isn't. `time` can be "day", "week", "month" and `trendsystem` specifies the way the maps are sorted (an integer)
- **get_author()** - a function returning a User object created from the author ID in the Map object.
- **get_highscore_user()** - same as `get_author()` but uses the highScoreUser ID.
- **get_trending_position(time, trendsystem)** - returns an integer (position in trending, 0 - first) if the map is in trending and if not raises the `mapNotInTrendingError` error

***

### Excluding class variables and functions there are also functions returning a map object!
- **get_maps(user_id, resultsPerPage, page)** - returns a list of user's maps. `user_id` is the ID of the user you want to see maps of.
- **get_top_maps(mode, time, trendsystem)** - returns a list of maps that are currently in one of the categories. Arguments are the same as in the `is_in_trending()` function.

***

### Code examples!
I promised that I will explain how the `get_user_maps()` works. Here's the explanation:
```py
import intersection

our_user = intersection.user.get_user(2452411)
maps = our_user.get_user_maps(50, 0)
# 50 is the highest possible about of maps in IC. The game won't allow you to have more so we now have all the maps of that user.
# We can now check if one of the maps is currently in trending

if maps[0].is_in_trending(2, "day", 1):
   print("This map is in trending!")
else:
   print("This map is not in trending :(")
```
We could also use the `get_maps()` function instead of creating the User object.
```py
import intersection

maps = intersection.map.get_maps(2452411, 50, 0)

if maps[0].is_in_trending("day", 1):
   print("This map is in trending!")
else:
   print("This map is not in trending :(")
```