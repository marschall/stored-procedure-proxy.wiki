To call a stored procedure you need to do two things:

1. create an interface that represents the stored procedures you want to call
1. create and instance of the interface

The interface is a simple POJO interface. If for example you have a `salesTax` stored procedure that takes a `NUMBER` and returns a `NUMBER` the interface declaration would look like this:
```java
public interface TaxProcedures {

  BigDecimal salesTax(BigDecimal subtotal);

}
```

The instance can be created using only a `javax.sql.DataSource`

```java
TaxProcedures taxProcedures = ProcedureCallerFactory.build(TaxProcedures.class, dataSource);

```

Invoking the interface method will then call stored procedure.

```java
taxProcedures.salesTax(new BigDecimal("100.00"));
```

will actually call the stored procedure.

## JDBI

[JDBI](http://jdbi.org) falls back to manual parameter registration for out parameters.

```java
OutParameters outParameters = handle.createCall("call plus1inout(?, ?);")
        .bind(0, argument)
        .registerOutParameter(1, Types.INTEGER)
        .invoke();
return outParameters.getInt(2);
```

Also notice the mixing of 0-based indices for input and 1-based indices for output.