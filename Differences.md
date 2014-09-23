## Differences to Jersey 1.x w/ Guice

This library does **NOT** use Guice's [GuiceServletContextListener](https://google-guice.googlecode.com/git/javadoc/com/google/inject/servlet/GuiceServletContextListener.html) to get things started. We use a slightly different [ServletContextListener](https://github.com/Squarespace/jersey2-guice/blob/master/src/main/java/com/squarespace/jersey2/guice/JerseyGuiceServletContextListener.java) implementation to bootstrap Guice and there are also two alternative approaches available (see [below](https://github.com/Squarespace/jersey2-guice#example)).

## Differences to Guice/HK2 Bridge

The Guice/HK2 Bridge has incomplete support for Guice (from a Guice user's perspective). It's OK for injecting Guice services into [HK2](https://hk2.java.net) but you'll probably not be very happy with the other way around. 

### Injecting Guice services into HK2

It works on the HK2 side as long as you don't use any of the following:

1. `javax.annotation.Nullable` ([JSR-305](https://jcp.org/en/jsr/detail?id=305))
2. [`com.google.inject.name.Named`](https://google-guice.googlecode.com/git/javadoc/com/google/inject/name/Named.html)
3. [`com.google.inject.Inject`](https://google-guice.googlecode.com/git/javadoc/com/google/inject/Inject.html)
4. Any custom [`BindingAnnotation`](https://code.google.com/p/google-guice/wiki/BindingAnnotations)

HK2 doesn't know anything about these annotations (they're not [Qualifiers](http://docs.oracle.com/javaee/6/api/javax/inject/Qualifier.html)) and ignores them as it's constructing the [Injectee](https://hk2.java.net/apidocs/org/glassfish/hk2/api/Injectee.html) (the equivalent of a [Key](https://google-guice.googlecode.com/git/javadoc/com/google/inject/Key.html) in Guice). If you're a Guice user you probably want to use all of them in your Jersey endpoints.

### Injecting HK2 services into Guice

Injecting [UriInfo](https://jsr311.java.net/nonav/javadoc/javax/ws/rs/core/UriInfo.html) & Co. with `@HK2Inject` is not fun.