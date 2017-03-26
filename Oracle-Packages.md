Oracle packages can contain both procedures and functions. We recommend creating one interface per Oracle package.

```java
public interface Taxes {

  BigDecimal salesTax(BigDecimal subtotal);

  BigDecimal stateTax(BigDecimal subtotal);

}
```

If we assume both procedures are in the same package called `p_taxes` we can either use a [naming strategy](Deriving-Names) or annotate the interface with `@Namespace`.

If we annotate the interface
```java
@Namespace("p_taxes")
public interface Taxes {

  BigDecimal salesTax(BigDecimal subtotal);

  BigDecimal stateTax(BigDecimal subtotal);

}
```

we enable package support with
```java
ProcedureCallerFactory.of(Taxes.clas, dataSource)
    .withNamespace()
    .build();
```

If we decided to go with a `NamingStrategy` instead of the annotation we enable package support and configure the `NamingStrategy` with
```java
ProcedureCallerFactory.of(Taxes.clas, dataSource)
    .withNamespaceNamingStrategy(NamingStrategy.lowerCase().thenPrefix("p_"))
    .build();
```