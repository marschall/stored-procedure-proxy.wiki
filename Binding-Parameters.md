The following ways to bind parameters are available:

* by index
* by index and type
* by name
* by name and type

per default in parameters are bound by index and out parameters are bound by index and type. The way to bind parameters can be changed by calling the `ProcedureCallerFactory#withParameterRegistration` method.

### Types

The JDBC types are derived from Java types. The following default mapping is used

| Java Type          | SQL type                  |
|--------------------|---------------------------|
| String             | `VARCHAR`                 |
| Integer            | `INTEGER`                 |
| int                | `INTEGER`                 |
| Long               | `BIGINT`                  |
| long               | `BIGINT`                  |
| Short              | `SMALLINT`                |
| short              | `SMALLINT`                |
| Byte               | `TINYINT`                 |
| byte               | `TINYINT`                 |
| BigDecimal         | `NUMERIC`                 |
| BigInteger         | `NUMERIC`                 |
| Float              | `REAL`                    |
| float              | `REAL`                    |
| Double             | `DOUBLE`                  |
| double             | `DOUBLE`                  |
| Blob               | `BLOB`                    |
| Clob               | `CLOB`                    |
| NClob              | `NCLOB`                   |
| LocalDate          | `DATE`                    |
| LocalTime          | `TIME`                    |
| LocalDateTime      | `TIMESTAMP`               |
| OffsetTime         | `TIME WITH TIMEZONE`      |
| OffsetDateTime     | `TIMESTAMP WITH TIMEZONE` |
| java.sql.Date      | `DATE`                    |
| java.sql.Time      | `TIME`                    |
| java.sql.Timestamp | `TIMESTAMP`               |
| SQLXML             | `SQLXML`                  |
| Boolean            | `BOOLEAN`                 |
| boolean            | `BOOLEAN`                 |
| Collection         | `ARRAY`                   |
| array              | `ARRAY`                   |

If the default implementation is not sufficient a either a custom implementation of `TypeMapper` and be passed or the `@ParameterType` annotation or the `type` attribute on the `@OutParameter` and `@ReturnValue` annotations can be used.

Note that JDBC requires that a type is always passed when registering an out parameter.

### Names

For in parameter names you can either compile with [-parameters](https://docs.oracle.com/javase/tutorial/reflect/member/methodparameterreflection.html) and optionally use a `NamingStrategy` e.g. to perfix every parameter with `p_`. Or use the `@ParameterName` name annotation.

For out parameters use the `name` attribute on the `@OutParameter` annotation. For functions binding the return value by name is generally not possible.

### Oracle PL/SQL Booleans

PL/SQL booleans in Oracle have to be mapped to [OracleTypes#PLSQL_BOOLEAN](https://docs.oracle.com/database/122/JAJDB/oracle/jdbc/OracleTypes.html#PLSQL_BOOLEAN).

You can either do this explicitly

```java
void booleanFunction(@ParameterType(oracle.jdbc.OracleTypes.PLSQL_BOOLEAN) boolean input);
```

or by calling `#withOracleTypeMapper()` or `#withOracleExtensions()` on the `ProcedureCallerFactory`. Unfortunately we have no way of telling PL/SQL booleans and "regular" booleans (numbers) apart so use this only if you don't mix them.

In both cases the type has to be passed to the parameter registration by calling `#withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)`

A full example may look like this, this does not require the `@ ParameterType` annotation
```java
procedure = ProcedureCallerFactory.of(OracleProcedures.class, dataSource)
    .withParameterRegistration(ParameterRegistration.INDEX_AND_TYPE)
    .withOracleTypeMapper() // withOracleExtensions() enables all extensions
    .build();
```

This requires at least the 12.2c JDBC driver, if you check the [interoperability matrix](http://www.oracle.com/technetwork/database/features/jdbc/index.html) the 12.2c driver can be used with the 11.2g database.