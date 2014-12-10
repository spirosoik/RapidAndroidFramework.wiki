## Example how to use AbstractApiManager

First of you must know how to use [Retrofit 1.7.0](http://square.github.io/retrofit/). All the requests to the service you want, they will be done Asynchronously because the ```AbstractApiManager``` extends an ```AbstractAsyncTask``` which produces [Otto Events 1.3.5](http://square.github.io/otto/) and makes the call via Reflection.

Let's assume that you want to fetch data from Foursquare API. You must do the followings:

* Create a new class ```FoursquareApiManager``` which extends ```AbstractApiManager<T>``` where ```T``` is the interface with the services you want to implement by Foursquare like ```/explore``` , ```/search```. eg.

```java
public interface FoursquareApiService {

    @GET("/venues/explore")
    Explore explore( //
                     @Query("ll") String ll, //
                     @Query("client_id") String clientId, //
                     @Query("client_secret") String clientSecret, //
                     @Query("limit") Integer limit, //
                     @Query("sortByDistance") Integer sortByDistance, //
                     @Query("v") String date //
    );

    @GET("/venues/search")
    SearchResult search( //
                         @Query("intent") String intent, //
                         @Query("radius") Integer radius, //
                         @Query("ll") String ll, //
                         @Query("client_id") String clientId, //
                         @Query("client_secret") String clientSecret, //
                         @Query("query") String query, //
                         @Query("limit") Integer limit, //
                         @Query("sortByDistance") Integer sortByDistance, //
                         @Query("v") String date//
    );
}
```

* Then implement the necessary method getApiUrl eg.

```java
    @Override
    protected String getApiUrl() {
        return Constants.FOURSQUARE_API_URL;
    }
```

* Create a constructor and  initialise the service (interface) for this ΑPI Manager eg.

```java
    public FoursquareApiManager()
    {
        RestAdapter.Builder restAdapterBuilder = getDefaultRestAdapterBuilder();
        this.service = restAdapterBuilder.build().create(FoursquareApiService.class);
    }
``` 

* Then create the methods you want to call the FoursquareServices eg.
 
```java
    /**
     * Get places from Foursquare
     */
    public void explore(String ll, String clientId, String clientSecret,
                        int limit, int sortByDistance, String v)
    {
        ApiRequestAttrs attrs = new ApiRequestAttrs(this, FoursquareResources.EXPLORE, ll, clientId,
                clientSecret, limit, sortByDistance, v);
        super.execute(attrs);
    }
``` 

Note: The ```ApiRequestAttrs``` includes the name of the service as a ```String``` in order to be invoked with Reflection and the other params are the necessary ```HTTP``` Requests Params. 