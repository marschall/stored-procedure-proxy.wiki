We recommend you create one instance of the stored procedure interface and use it for the entire lifetime of your application. We do not recommend creating an instance of the stored procedure interface interface every time you  call a stored procedure.

There are two reasons for this. First creating a new instance involves creating a proxy which puts pressure on [Metaspace](https://blogs.oracle.com/poonam/entry/about_g1_garbage_collector_permanent). Second we cache meta information about a call so the second time we no longer need perform reflection and can allocate fewer objects.

## Spring

If you use Spring we recommend you make the stored procedure interface instance a bean with the singleton scope which is the default scope.

```java
@Configuration
public class TaxProceduresConfiguration {

  @Autowired
  private DataSource dataSource;

  @Bean
  public TaxProcedures taxProcedures() {
    return ProcedureCallerFactory.build(TaxProcedures.class, dataSource);
  }

}
```

If you're using Spring XML configuration you'll probably have to use a factory method or even factory bean.

## CDI

If you use CDI we recommend you make the stored procedure interface instance [ApplicationScoped](https://docs.oracle.com/javaee/7/api/javax/enterprise/context/ApplicationScoped.html).

```java
public class TaxProceduresProducer {

  @Resource(name="jndi/name/of/the/DataSource")
  private DataSource dataSource;

  @Produces
  @ApplicationScoped
  public TaxProcedures taxProcedures() {
    return ProcedureCallerFactory.build(TaxProcedures.class, dataSource);
  }

}
``` 

## Guice

If you use Guice we recommend you make the stored procedure interface instance
[Singleton](https://docs.oracle.com/javaee/7/api/javax/inject/Singleton.html) scoped.

```java
public class TaxProceduresModule extends AbstractModule  {

  @Inject
  private DataSource dataSource;

  @Provides
  @Singleton
  public TaxProcedures taxProcedures() {
    return ProcedureCallerFactory.build(TaxProcedures.class, dataSource);
  }

}
``` 