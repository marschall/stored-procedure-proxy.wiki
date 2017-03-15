The [Columbian Coffe](https://docs.oracle.com/javase/tutorial/jdbc/basics/storedprocedures.html) is a tutorial by Oracle on how to use JDBC and stored procedures. This is inspired by an spwrap [article](https://dzone.com/articles/using-spwrap-to-simplify-calling-stored-procedures) on how to use spwarp to for the example. The sources can be found in the [examples repository](https://github.com/marschall/stored-procedure-examples/tree/master/src/test/java/com/github/marschall/storedprocedureexamples/coffee).

The example is fairly small and contains only three procedures.

## OutParameter

The first procedure is fairly simply and contains only a in and an out parameter

```sql
create procedure GET_SUPPLIER_OF_COFFEE(IN coffeeName varchar(32), OUT supplierName varchar(40))
  begin
    -- ...
  end;
```

This can be mapped fairly directly to Java.

```java
public interface Coffee {


  @OutParameter
  String getSupplierOfCoffee(String coffeeName);

}
```

If the inout parameter wasn't the last parameter we would have to configure the index by setting `@OutParameter(index=)`. The name of the interface can be chosen freely. We only have to make sure the `getSupplierOfCoffee` method name is mapped to `GET_SUPPLIER_OF_COFFEE` in SQL.

```java
Coffee coffee = ProcedureCallerFactory.of(Coffee.class, this.dataSource)
    // getSupplierOfCoffee -> get_Supplier_Of_Coffee -> GET_SUPPLIER_OF_COFFEE
    .withProcedureNamingStrategy(NamingStrategy.snakeCase().thenUpperCase())
    .build();
```

## RefCursor

The second procedure uses a ref cursor to return a result set

```sql
create procedure SHOW_SUPPLIERS()
  begin
    select SUP_NAME, COF_NAME
    -- ...
  end;
```

```java
  List<CoffeeSupplier> showSuppliers(ValueExtractor<CoffeeSupplier> extractor);
```

## InOutParameter

The final procedure uses an inout parameter to return a result.

```sql
create procedure RAISE_PRICE(IN coffeeName varchar(32), IN maximumPercentage float, INOUT newPrice numeric(10,2))
  begin
    main: BEGIN
      -- ...
  end;
```

This can be mapped fairly directly to Java.

```java
  @InOutParameter
  BigDecimal raisePrice(String coffeeName, float maximumPercentage, BigDecimal newPrice);
```

If the inout parameter wasn't the last parameter we would have to configure the index by setting `@InOutParameter(index=)`