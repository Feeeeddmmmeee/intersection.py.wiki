# API Reference
This section contains all the documentation.

## User
*class* intersection.User()
- Attributes
   * [objectId](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#objectid)
   * [gameVersion](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#gameversion)
   * [lastLogin](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#lastlogin)
   * [maps](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#maps)
   * [name](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#name)
   * [followers](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#followers)

- Methods
   * def [get_user_maps](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_user_maps)
### objectId
- ID of the user
- Type: int 
### gameVersion
- Version of the game the user uses
- Type: int
### lastLogin
- Date in milliseconds of the user's last login in the game
- Type: int
### maps
- Amount of maps
- Type: int
### name
- The user's name
- Type: str
### followers
- Amount of followers
- Type: int
### get_user_maps(**kwargs)
- Maps created by the user
- Returns: list of [Map]()