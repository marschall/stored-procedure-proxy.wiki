### Oracle PL/SQL Booleans

PL/SQL booleans in Oracle have to be mapped to [OracleTypes#PLSQL_BOOLEAN](https://docs.oracle.com/database/122/JAJDB/oracle/jdbc/OracleTypes.html#PLSQL_BOOLEAN).

You can either do this explicitly

```java
void booleanFunction(@ParameterType(oracle.jdbc.OracleTypes.PLSQL_BOOLEAN) boolean input);
```

or by calling `#withOracleTypeMapper()` or `#withOracleExtensions()` on the `ProcedureCallerFactory`. Unfortunately we have no way of telling PL/SQL booleans and SQL booleans (0/1) apart so use this only if you don't mix them.

In both cases the type has to be passed to the parameter registration by calling `#withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)`

A full example may look like this, this does not require the `@ ParameterType` annotation
```java
procedure = ProcedureCallerFactory.of(OracleProcedures.class, dataSource)
    .withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)
    .withOracleTypeMapper() // withOracleExtensions() enables all extensions
    .build();
```

This requires at least the 12.2c JDBC driver, if you check the [interoperability matrix](http://www.oracle.com/technetwork/database/features/jdbc/index.html) the 12.2c driver can be used with the 11.2g database.