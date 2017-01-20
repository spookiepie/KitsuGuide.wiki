This is a simple android application, that uses the kitsu.io Api (https://kitsu.io/api/edge/) for requests.
This application is designed for easy browsing thru Kitsu anime archives, and searching the specific anime by it's name. This application was made as a part of my test assignment, when i applied for position of junior android developer. So i decided to share my code with others, maybe someone will improve this app, or even use it as a base to create Kitsu mobile app with same functionality as a site.

![Main view](https://github.com/spookiepie/KitsuGuide/blob/master/Screenshot_2017-01-19-15-34-57-603_ua.example.pie.animesearch.png)             ![Detailed view1](https://github.com/spookiepie/KitsuGuide/blob/master/Screenshot_2017-01-19-15-37-02-529_ua.example.pie.animesearch.png)       ![Detailed view 2](https://github.com/spookiepie/KitsuGuide/blob/master/Screenshot_2017-01-19-15-37-15-254_ua.example.pie.animesearch.png)

The application allows user to search anime by name, and displays all suited results as a list view under search bar.
User is able to tap on result and go to detailed view page, where he can see detailed description of anime. From detailed view screen user is able to watch anime's trailer on Youtube, and add anime to favorites.

All requests are done with Retrofit 2.0 library, Json from the server are parsed with Gson library. All images are shown with UniversalImageLoader. The application is using Realm database to store favorites.