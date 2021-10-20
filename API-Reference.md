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
   * def [get_user_maps](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_user_mapskwargs)
### objectId
- ID of the user
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### gameVersion
- Version of the game the user uses
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### lastLogin
- Date in milliseconds of the user's last login in the game
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### maps
- Amount of maps
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### name
- The user's name
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### followers
- Amount of followers
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### get_user_maps(**kwargs)
- Maps created by the user
- Type: [list](https://docs.python.org/3/glossary.html#term-list) of [Map](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#map)

## Map
*class* intersection.Map()
- Attributes
   * [name]()
   * [desc]()
   * [gameModeGroup]()
   * [fileName]()
   * [fileExt]()
   * [author]()
   * [created]()
   * [updated]()
   * [gameVersion]()
   * [votesUp]()
   * [votesDown]()
   * [highScore]()
   * [highScoreUser]()
   * [fullyUploaded]()
   * [mapVersion]()
   * [targetScore]()
   * [favorites]()
   * [deleted]()
   * [objectId]()
   * [authorName]()

- Methods
   * def [get_author]()
   * def [get_highscore_user]()
   * def [is_in_trending]()
   * def [get_trending_position]()
   * def [get_comments]()
   * def [get_thumbnail_url]()
   * def [get_highscores]()
### name
- The name of the map
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### desc
- The description of the map
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### gameModeGroup
- ID of the game mode the map is in
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### fileName
- The name of the map's file
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### fileExt
- The map file's extension (.trzmap)
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### author
- The author's ID
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### created
- Date of the map's creation in milliseconds
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### updated
- Date in milliseconds of the last update
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### gameVersion
- Version of the game required to play the map
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### votesUp
- Amount of likes
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### votesDown
- Amount of dislikes
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### highScore
- The highest score
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### highScoreUser
- User who made the highscore
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### fullyUploaded
- A boolean value indicating whether the map has been fully uploaded or not
- Type: [bool](https://docs.python.org/3/library/functions.html#bool)
### mapVersion
- The version of the map
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### targetScore
- Target score for traffic controller maps
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### favorites
- Amount of hearts under the map
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### deleted
- A bool indicating whether the map has been deleted or not
- Type: [bool](https://docs.python.org/3/library/functions.html#bool)
### objectId
- The map's ID
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### authorName
- The author's name
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)