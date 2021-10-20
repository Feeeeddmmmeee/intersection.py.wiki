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
   * [name](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#name-1)
   * [desc](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#desc)
   * [gameModeGroup](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#gamemodegroup)
   * [fileName](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#filename)
   * [fileExt](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#fileext)
   * [author](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#author)
   * [created](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#created)
   * [updated](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#updated)
   * [gameVersion](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#gameversion-1)
   * [votesUp](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#votesup)
   * [votesDown](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#votesdown)
   * [highScore](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#highscore)
   * [highScoreUser](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#highscoreuser)
   * [fullyUploaded](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#fullyuploaded)
   * [mapVersion](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#mapversion)
   * [targetScore](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#targetscore)
   * [favorites](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#favorites)
   * [deleted](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#deleted)
   * [objectId](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#objectid-1)
   * [authorName](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#authorname)

- Methods
   * def [get_author](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_author)
   * def [get_highscore_user](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_highscore_user)
   * def [is_in_trending](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#is_in_trendingkwargs)
   * def [get_trending_position](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_trending_positionkwargs)
   * def [get_comments](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_commentskwargs)
   * def [get_thumbnail_url](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_thumbnail_url)
   * def [get_highscores](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#get_highscoreskwargs)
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
### get_author()
- Returns the author object
- Type: [User](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#user)
### get_highscore_user()
- Returns the highscore user object
- Type: [User](https://github.com/Feeeeddmmmeee/intersection.py/wiki/API-Reference#user)
### is_in_trending(**kwargs)
- Checks whether the map is in a certain trending category
- Type: [bool](https://docs.python.org/3/library/functions.html#bool)
### get_trending_position(**kwargs)
- Checks the map's position in a certain trending category (starting from 0)
- Type: [int](https://docs.python.org/3/library/functions.html#int)
### get_comments(**kwargs)
- Returns comments matching the given criteria
- Type: [list](https://docs.python.org/3/glossary.html#term-list) of [Comment]()
### get_thumbnail_url()
- Returns the map's thumbnail url
- Type: [str](https://docs.python.org/3/library/stdtypes.html#str)
### get_highscores(**kwargs)
- Returns highscores matching the given criteria 
- Type: [list](https://docs.python.org/3/glossary.html#term-list) of [Highscore]()