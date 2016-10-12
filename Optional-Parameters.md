If your stored procedures have optional parameters with default values the best way to deal with them is to overload them on the Java side.

Says for example the `salesTax` stored procedure takes an optional state parameter the best way to model this would be like this:

```java
public interface TaxProcedures {

  BigDecimal salesTax(BigDecimal subtotal);

  BigDecimal salesTax(BigDecimal subtotal, String state);

}
```