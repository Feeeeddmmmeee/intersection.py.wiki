# intersection.py
### intersection.py is an API wrapper designed to make your life simpler while working with IC's API. You can check other pages for more in depth documentation. It is recommended to see the documentation of the User class first.

There are 2 main classes used across the entire project. These classes are:

- User - a class representing an IC user. Every user class has an ID, a name, followers and so on.

- Map - map is a class representing an IC map (what a surprise). It has a lot more values compared to the user class.

There's also a smaller class used just to get the urls for the API. (You shouldn't touch it in most cases)
 
 - URLs - this class has a few values including a base url that every request starts with and depending on the function you run returns API data as a json.


Each class has its own documentation page that includes code examples.