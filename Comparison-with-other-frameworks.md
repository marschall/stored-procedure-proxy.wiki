For comparison with other frameworks consider the following stored procedure

```sql
CREATE procedure plus1inout (IN arg int, OUT res int)
BEGIN ATOMIC
  SET res = arg + 1;
END
/;
```

It is taken from the [Spring Data JPA - JPA 2.1 example](https://github.com/spring-projects/spring-data-examples/tree/master/jpa/jpa21) and uses HSQLDB syntax.

## JDBC

## Stored Procedure Proxy

With Stored Procedure Proxy you simply create an interface with a method for the stored procedure you want to call. You can have multiple methods in this interface, one for each stored procedure you want to call.

```java
public interface ComparisonExample {

  @OutParameter
  int plus1inout(int arg);

}
```

A couple of things to take node:
- we give the method the same name as the stored procedure, see [Deriving Names](Deriving-Names) for more information
- we use primitive types to document that neither the argument nor the return value can be null
- we use Java data types matching the SQL data types, see [Binding Parameters](Binding-Parameters) for more information, `Integer` would work just the same
- we use `@OutParameter` to document the result is retrieved using an out parameter rather than a return value, see [Result Extraction](Result-Extraction) for more information

Then we create an instance of the interface using a `DataSource`

```java
ComparisonExample procedures = ProcedureCallerFactory.build(ComparisonExample.class, this.dataSource);
```

and finally call the stored procedure using a normal Java method invocation

```java
int result = procedures.plus1inout(1);
```