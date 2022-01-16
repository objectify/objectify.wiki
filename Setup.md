# Setting up Objectify in a project

## Add `objectify.jar` and `guava.jar` to your project

If you are using [[Maven|MavenRepository]], all necessary transitive dependencies will be included in your project. If you are not using Maven, see the `<dependencies>` section in `pom.xml` for current required dependencies.

## Initialize the `ObjectifyService` (required for v6+)

Call `ObjectifyService.init()` in the bootstrap of your application; a servlet context listener is ideal. The default `init()` will connect to the default `DatastoreService` configured for your environment, using Google's default discovery rules. If you need custom connection logic (or wish to enable the memcache service), construct an `ObjectifyFactory` and pass it to `init()`. See the constructor javadoc for `ObjectifyFactory` for more information.

This is also a great place to register your POJO entity classes.

```xml
<listener>
	<listener-class>com.example.YourBootstrapper</listener-class>
</listener>
```
```java
public class YourBootstrapper implements ServletContextListener {
	public void contextInitialized(ServletContextEvent event) {
		ObjectifyService.init();
                ObjectifyService.register(YourEntity.class);
		// etc...
	}
}
```

## Initialising the ObjectifyService to work with emulator (APPLIES TO V6)
Objectify may require you to install the Datastore Emulator, you can do this via
```
gcloud components install cloud-datastore-emulator

gcloud beta emulators datastore start --host-port=localhost:8484
```

This will set up a datastore instance locally and allow you to interact with it. Within the objectify initialisation, you may also want to specify the target instance for the ObjectifyService to use

```
ObjectifyService.init(new ObjectifyFactory(
    DatastoreOptions.newBuilder()
        .setHost("http://localhost:8484")
        .setProjectId("my-project")
        .build()
        .getService()
));
```

## Enable `ObjectifyFilter` for your requests

Objectify requires a filter to clean up any thread-local transaction contexts and pending asynchronous operations that remain at the end of a request.  Add this to your WEB-INF/web.xml:

```xml
<filter>
	<filter-name>ObjectifyFilter</filter-name>
	<filter-class>com.googlecode.objectify.ObjectifyFilter</filter-class>
</filter>
<filter-mapping>
	<filter-name>ObjectifyFilter</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
```

If you are using something >= `Servlet API 3.0` (without `web.xml`), you can provide a WebFilter with the following code:
```java
import javax.servlet.annotation.WebFilter;
import com.googlecode.objectify.ObjectifyFilter;

@WebFilter(urlPatterns = {"/*"})
public class ObjectifyWebFilter extends ObjectifyFilter {}
```

### Guice Alternative

If you use Guice, you don't use web.xml to define filters.  Add this to your servlet module:

```java
filter("/*").through(ObjectifyFilter.class);
```

...and this to your business module:

```java
bind(ObjectifyFilter.class).in(Singleton.class);
```

## Enable static imports in Eclipse

This step is optional, but will help prevent you from typing `ObjectifyService.ofy()` over and over again.

Eclipse does not automatically add static imports when you Organize Imports.  By default, it won't even complete static imports when you type _`ofy`[cmd-space]_.  If you want to save yourself a lot of typing, add a "Favorite" static import for `ObjectifyService.ofy()`.

Visit **Window » Preferences » Java » Editor » Content Assist » Favorites** and add this new member:

```
com.googlecode.objectify.ObjectifyService.ofy
```

Now, when you type _`ofy`[cmd-space]_, Eclipse will add a static import for you.

More details can be found in [this stackoverflow question](http://stackoverflow.com/questions/288861/eclipse-optimize-imports-to-include-static-imports).

## Android Studio Setup 2.0
Hint: In Android Studio IDE switch from Android View to Project Files View (left bar on top of file structure). You will find the WEB-INF directory under the backend (appengine) module

* Follow instruction in the **Enable `ObjectifyFilter` for your requests** section (web.xml file).

* Modify the **build.gradle** file...find the **dependencies** 

```xml
dependencies {
    appengineSdk 'com.google.appengine:appengine-java-sdk:1.9.28'
    //com/google/appengine/api/datastore/AsyncDatastoreService
    //Caused by: java.lang.NoClassDefFoundError: com/google/appengine/api/datastore/AsyncDatastoreService
    //at com.googlecode.objectify.ObjectifyService.<clinit>(ObjectifyService.java:21) 
    compile 'com.google.appengine:appengine-endpoints:1.9.28' //add this line to avoid upper comment
    compile 'com.google.appengine:appengine-endpoints-deps:1.9.28' //works also without this line
    compile 'javax.servlet:servlet-api:2.5'
    compile fileTree(include: ['*.jar'], dir: 'libs')
    compile 'com.google.guava:guava:19.0'//add this
    compile 'com.googlecode.objectify:objectify:5.1.17'  //works with ObjectifyFilter in web.xml
    //compile 'com.googlecode.objectify:objectify:5.0.5' //works without ObjectifyFilter in web.xml
    //compile 'com.googlecode.objectify:objectify:4.1.3' //works without ObjectifyFilter in web.xml
}
```
Change com.googlecode.objectify:objectify:5.1.17 with com.googlecode.objectify:objectify:X.X.X the version of the Objectify you are using.

Hint:After Project Sync, Build->Clean Project then
after Backend Run (local), check in file explorer your project data structure YourProject\backend\build\exploded-app\WEB-INF\lib if it contains right dependency jars.

Hint: You don't need to copy jar files manually and making lib map under WEB-INF (gradle will do it for you).

## Google Cloud Functions Setup
First [setup the Google Datastore access](https://cloud.google.com/datastore/docs/reference/libraries) then use this simple example code:
```java
import java.util.List;
import java.io.Closeable;
import com.google.cloud.functions.HttpRequest;
import com.google.cloud.functions.HttpFunction;
import com.google.cloud.functions.HttpResponse;
import com.googlecode.objectify.ObjectifyService;

public class MyCloudFunction implements HttpFunction {

    static {
        ObjectifyService.init();
        ObjectifyService.register(MyEntity.class);
    }

    @Override
    public void service(HttpRequest request, HttpResponse response) throws Exception {
        try (Closeable closeable = ObjectifyService.begin()) {
            final List<MyEntity> list = ObjectifyService.ofy().load().type(MyEntity.class).list();
            ...
        }
    }

}
```
## Building Objectify From Source

If you would like to build Objectify from source, see [[ContributingToObjectify]].

## Using Objectify v6 in Junit tests
To initialize the local datastore and objectify, copy the LocalDatastoreExtension and the ObjectifyExtension from com.googlecode.objectify.test.util. Then extend your testcase with `@ExtendWith({LocalDatastoreExtension.class, ObjectifyExtension.class})`. Then register your classes and translators, or modify your ObjectifyExtension to register the classes.