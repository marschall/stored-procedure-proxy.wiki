Oracle offers two kinds of booleans, SQL booleans (`NUMBER` 0/1) and PL/SQL booleans, they have to be bound differently.

### SQL Booleans

SQL booleans are actually just the numbers 0 and 1, much like [C booleans](https://en.wikipedia.org/wiki/Boolean_data_type#C.2C_C.2B.2B.2C_Objective-C.2C_AWK). Nevertheless they can be mapped automatically.

```java
void booleanFunction(boolean input);
```

It is important to note that this only works as long as parameters are not [bound by type](Binding-Parameters). If such a binding is used then the type has to be explicitly stated

```java
void booleanFunction(@ParameterType(java.sql.Types.NUMERIC boolean input);
```

### Oracle PL/SQL Booleans

PL/SQL booleans in Oracle have to be mapped to [OracleTypes#PLSQL_BOOLEAN](https://docs.oracle.com/database/122/JAJDB/oracle/jdbc/OracleTypes.html#PLSQL_BOOLEAN).

```java
void booleanFunction(@ParameterType(oracle.jdbc.OracleTypes.PLSQL_BOOLEAN) boolean input);
```

Alternatively calling `#withOracleTypeMapper()` or `#withOracleExtensions()` on the `ProcedureCallerFactory` will automatically do this for all booleans.

In both cases the type has to be passed to the [parameter registration](Binding-Parameters) by calling `#withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)`

A full example may look like this, this does not require the `@ ParameterType` annotation
```java
procedure = ProcedureCallerFactory.of(OracleProcedures.class, dataSource)
    .withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)
    .withOracleTypeMapper() // withOracleExtensions() enables all extensions
    .build();
```

This requires at least the 12.2c JDBC driver, if you check the [interoperability matrix](http://www.oracle.com/technetwork/database/features/jdbc/index.html) the 12.2c driver can be used with the 11.2g database.