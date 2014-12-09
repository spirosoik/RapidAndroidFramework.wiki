## Example how to use AbstractApiManager

First of you must know how to user [Retrofit]](http://square.github.io/retrofit/)
Let's assume that you want to fetch data from Foursquare API. You must do the followings:

* Create a new class ```FoursquareApiManager``` which extends ```AbstractApiManager<T>``` . 