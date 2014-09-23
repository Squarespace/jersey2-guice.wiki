## Available Injections

The following items are available for injection (on top of [ServletModule's](https://github.com/google/guice/wiki/ServletModule) bindings). You can customize the list by extracting more things from the [ServiceLocator](https://hk2.java.net/nonav/hk2-api/apidocs/org/glassfish/hk2/api/ServiceLocator.html).

1. org.glassfish.hk2.api.ServiceLocator
2. javax.ws.rs.core.Application
3. javax.ws.rs.ext.Providers
4. javax.ws.rs.core.UriInfo
5. javax.ws.rs.core.HttpHeaders
6. javax.ws.rs.core.SecurityContext
7. javax.ws.rs.core.Request

## Example

```
// Guice Module
AbstractModule module = new AbstractModule() {
  @Override
  protected void configure() {
    bind(String.class)
      .annotatedWith(Names.named("name"))
      .toInstance("Hello, World!");
  }
};
```

### ServletContextListener

```
public class MyApplication extends JerseyGuiceServletContextListener {

  @Override
  protected List<? extends Module> modules() {
    return Arrays.asList(module);
  }
}
```

### ServiceLocatorGenerator (SPI)

```
META-INF/services/org.glassfish.hk2.extension.ServiceLocatorGenerator
  -> my.package.MyApplication
public class MyApplication extends JerseyServiceLocatorGeneratorSPI {

  @Override
  protected List<? extends Module> modules() {
    return Arrays.asList(module);
  }
}
```

### Reflection

```
public static void main(String[] args) {
  ServiceLocator locator = BootstrapUtils.newServiceLocator();
  Injector injector = BootstrapUtils.newInjector(locator, Arrays.asList(module));
  
  BootstrapUtils.install(locator);

  // Start Jetty!
}
```

```
@Path("/hello")
public class MyResource {

  @Inject
  @Named("name")
  private String value;

  @GET
  @Produces(MediaType.TEXT_PLAIN)
  public String sayHello() {
    return value;
  }
}

```

### AOP

```
@Path("/my-resource")
public class MyResource {
  @GET
  @Produces(MediaType.TEXT_PLAIN)
  @MyAnnotation
  public String sayHello() {
    return "Hello, World!";
  }
}

AbstractModule module = new AbstractModule() {
  @Override
  protected void configure() {
    bind(MyResource.class);

    bindInterceptor(Matchers.any(), 
        Matchers.annotatedWith(MyAnnotation.class), 
        <<MethodInterceptor>>);
  }
};

```