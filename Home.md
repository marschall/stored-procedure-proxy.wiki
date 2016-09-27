# Stored Procedure Proxy

To call a stored procedure you need to do two things
1. create an interface that represents the stored procedures
1. create and instance of the interface

## Exception Translation

There different ways how you can handle exceptions.

* If the method declares `throws SQLException` no exception translation will happen and the original exception will be propagated.
* If the does not method declare `throws SQLException` exception translation to an UncheckedSQLException will happen.
* If the does not method declare `throws SQLException` exception and Spring is present translation will happen using Spring `DataAccessException` hierarchy.


## Supported Types

All types that your JDBC driver supports through `#getObject` and `#setObject` are supported, we just delegate to the driver. Primitive types are supported and we automatically box and unbox them for you.