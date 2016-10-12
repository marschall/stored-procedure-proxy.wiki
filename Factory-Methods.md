It can be convenient to have the factory method to create the interface instance in the interface itself

```java
public interface Demo {

  void blitz();

  public static Demo newInstance(DataSource dataSource) {
    return ProcedureCallerFactory.of(Demo.class, dataSource)
      .withProcedureNamingStrategy(NamingStrategy.capitalize().thenPrefix("sp_"))
      .build();
  }

}
```