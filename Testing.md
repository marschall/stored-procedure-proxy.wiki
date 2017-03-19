Stored procedure interfaces can easily used in testing without requiring database access. You can either use [stubbing or mocking](https://en.wikipedia.org/wiki/Mock_object).

Given an interface

```java
public interface TaxProcedures {

  BigDecimal salesTax(BigDecimal subtotal);

}
```

### Stubbing

You can simply implement the interface for tests.

```java
public class StubTaxProcedures implements TaxProcedures {

  public BigDecimal salesTax(BigDecimal subtotal) {
    return subtotal.multiply(new BigDecimal("0.06"));
  }

}
```

### Mocking

Or you can use a mocking framework like [Mockito](http://mockito.org)

```java
TaxProcedures procedures = mock(TaxProcedures.class);
when(procedures.salesTax(any())).thenReturn(new BigDecimal("6.01"));
```