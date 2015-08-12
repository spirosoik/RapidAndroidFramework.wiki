As we described the application uses a Dependency Injection framework which is called [Dagger](http://square.github.io/dagger/). So, firstly we must inject the [```AnalyticsManager```](https://github.com/GR8-LLC/android/blob/master/app/src/main/java/com/gratefriends/app/managers/AnalyticsManager.java) into the ```ObjectGraph``` of the application (specifically into the ```AppModule```). 

We can easily do it as shown below:

```java
@Module(
    complete = false,
    injects = {},
    library = true)
public class AppModule 
{
    @Provides
    @Singleton
    AnalyticsManager provideAnalyticsManager()
    {
        return AnalyticsManager.getInstance();
    }

}
```

Next, we can use this the manager when we inject it into the context we want. eg.

```java
public class ExampleActivity extends AbstractActivity 
{
    //Configuration
    @Inject
    AnalyticsManager analyticsManager;    
    
    @Inject
    EnvironmentManager environmentManager;

   /**
     * The screen name you want to track in google analytics
     * or logging
     */
    protected String SCREEN_NAME = "ExampleScreen";

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {        
        // Track Analytics
        if (environmentManager.canTrackGA()) {
            analyticsManager.initTracker(this, BaseApplication.TrackerName.APP_TRACKER);
            analyticsManager.trackScreenView(SCREEN_NAME);
        }
    }

}
```

NOTE: Please check firstly if the current environment allows to track in GA, because during the developmentbuilds, we disabled the feature in order to avoid vanity/crap metrics. So this feature is based on the current environment. (ONLY to production and staging we can track metrics - staging has a different key from production - ping me to add you into the dashboard)