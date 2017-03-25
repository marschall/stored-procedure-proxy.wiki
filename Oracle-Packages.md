Oracle packages can contain both procedures and functions. We recommend creating one interface per Oracle package.

```java
public interface Taxes {

  BigDecimal salesTax(BigDecimal subtotal);

  BigDecimal stateTax(BigDecimal subtotal);

}
```

If we assume the package is called `p_taxes` we can either use a [naming strategy](Deriving-Names) or annotate the interface with `@Namespace`.