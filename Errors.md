## Error messages can be very useful when it comes to identifying what's not working in your app.

### This API wrapper comes with the following error messages:
- **mapNotInTrendingError** - This error is only raised when you try to use the `trending_position()` function but the map is not in trending.
- **mapNotFoundError** - Can be caused by everything that is related to getting map information and is raised when the requested map doesn't exist.
- **userNotFoundError** - The same as `mapNotFoundError` but for users.

### Examples of what can cause errors.
- Invalid user IDs:
```py
import intersection

# Not every ID points to an user. Users with IDs from 10 to 100 don't exist
# This line of code will cause the userNotFoundError error to appear
user = intersection.user.get_user(11)
```
The error message may look like this:
```sh
Traceback (most recent call last):
  File "c:/Users/your-directory/your-file.py", line 5, in <module>
    user = intersection.user.get_user(11)
  File "c:\Users\your-directory\intersection\user.py", line 108, in get_user
    api = intersection.url.url.user_info(id)
  File "c:\Users\your-directory\intersection\url\url.py", line 41, in user_info
    raise intersection.errors.errors.userNotFoundError
intersection.errors.errors.userNotFoundError: The requested user does not exist!
```
- Trying to get map info using `get_top_maps()` but not specifying the arguments correctly:
```py
import intersection

# If any of the arguments is incorrect this function will raise an error
maps = intersection.map.get_top_maps("invalidArg1", "invalidArg2", "invalidArg3")
```
This time the error message will be slightly different but still somewhat similar:
```sh
Traceback (most recent call last):
  File "c:/Users/your-directory/your-file.py", line 4, in <module>
    maps = intersection.map.get_top_maps("invalidArg1", "invalidArg2", "invalidArg3")
  File "c:\Users\your-directory\intersection\url\url.py", line 160, in get_top_maps
    api = intersection.url.url.map_top(mode, time, trendsystem)
  File "c:\Users\your-directory\intersection\url\url.py", line 53, in map_top
    raise intersection.errors.errors.mapNotFoundError
intersection.errors.errors.mapNotFoundError: The requested map does not exist!
```