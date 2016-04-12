# Setting up Objectify in a project

## Add `objectify.jar` and `guava.jar` to your project

If you are using [[Maven|MavenRepository]], all necessary transitive dependencies will be included in your project.

If you are manually including jars, add `objectify-N.N.N.jar` and `guava-N.N.N.jar` to your project's WEB-INF/lib directory. [Google Guava](https://code.google.com/p/guava-libraries/) provides a number of incredibly useful classes that you should be using in your project anyways. Note: You want the regular guava jar, not the -gwt jar.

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

## Android Studio Setup

* Copy the jar files as indicated in the "**Add `objectify.jar` and `guava.jar` to your project**" section

Hint: You will find the WEB-INF directory under the backend (appengine) module

* Follow instruction in the **Enable `ObjectifyFilter` for your requests** section

* Modify the **build.gradle** file...find the **dependencies** section first

```xml
dependencies {
  appengineSdk 'com.google.appengine:appengine-java-sdk:1.9.18'
  compile 'com.google.appengine:appengine-endpoints:1.9.18'
  compile 'com.google.appengine:appengine-endpoints-deps:1.9.18'
  compile 'com.googlecode.objectify:objectify:X.X.X'
  compile 'javax.servlet:servlet-api:2.5'
}
```

X.X.X denotes the version of the Objectify you are using.

## Building Objectify From Source

If you would like to build Objectify from source, see [[ContributingToObjectify]].