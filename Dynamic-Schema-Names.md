If your stored procedures are in a different schema who's name can only be determined at runtime you can use the following pattern

```java
ProcedureCallerFactory.of(MyProcedures.class, dataSource)
    .withSchemaNamingStrategy(ignored -> determineSchemaName())
    .build();
```