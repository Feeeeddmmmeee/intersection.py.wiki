## Tools are a new feature implemented in the 1.2.0 version allowing you to easily get users with the highest amount of followers or maps with the most likes from a given list or just arguments.

### As for now the mentioned functions are:
- **compare_user_followers(\*args)** - Returns the user with the most followers. You can pass in a list, separate arguments or even several lists as arguments (make sure to do it like this: `compare_user_followers(*example_list)` or `compare_user_followers(example_variable)`
- **compare_map_likes(\*args)** - Works exactly like **compare_user_followers()** but compares map likes and returns a Map object.

### Quick examples
You can pass in a few User objects like this:
```py
import intersection
from intersection.ext import tools

example_user_object0 = intersection.user.get_user(2452411)
example_user_object1 = intersection.user.get_user(2)

# This print function will print the name of the user with more followers
print(tools.compare_user_followers(example_user_object0, example_user_object1).name)
```

Passing in lists :
```py
import intersection
from intersection.ext import tools

example_map_list = intersection.map.get_maps(2452411, 50, 0)

# This will print the name of the map with the most likes inside that list
print(tools.compare_map_likes(*example_map_list).name)
```
