```java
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

```java
public class MyApplication extends JerseyGuiceServletContextListener {

  @Override
  protected List<? extends Module> modules() {
    return Arrays.asList(module);
  }
}
```

### ServiceLocatorGenerator (SPI)

```java
META-INF/services/org.glassfish.hk2.extension.ServiceLocatorGenerator
  -> my.package.MyApplication
public class MyApplication extends JerseyServiceLocatorGeneratorSPI {

  @Override
  protected List<? extends Module> modules() {
    return Arrays.asList(module);
  }
}
```

### main() method

```java
public static void main(String[] args) {
  ServiceLocator locator = BootstrapUtils.newServiceLocator();
  Injector injector = BootstrapUtils.newInjector(locator, Arrays.asList(module));
  
  BootstrapUtils.install(locator);

  // Start Jetty!
}
```

```java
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

```java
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