If your stored procedure returns a result there are three different way of how you can retrieve the result.

## Out Parameter

For stored procedures that use out parameter use the `@OutParameter` annotation.

```java
public interface TaxProcedures {

  @OutParameter
  BigDecimal salesTax(BigDecimal subtotal);

}
```

The out parameter is assumed to be the last parameter of the stored procedure. If the out parameter has a different index use the `index` attribute.

```java
public interface TaxProcedures {

  @OutParameter(index = 1) // JDBC indices are 1-based
  BigDecimal salesTax(BigDecimal subtotal);

}
```

## Return Value

For SQL functions rather than stored procedures use the `@ReturnValue` annotation

```java
public interface TaxProcedures {

  @ReturnValue
  BigDecimal salesTax(BigDecimal subtotal);

}
```

## ResultSet

Some JDBC drivers (e.g.. H2) don't support out parameter but return the values in a `ResultSet`, in this case add neither annotation.

```java
public interface TaxProcedures {

  BigDecimal salesTax(BigDecimal subtotal);

}
```

## Ref Cursor