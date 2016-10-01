There different ways how you can handle exceptions.

* If the method declares `throws SQLException` no exception translation will happen and the original exception will be propagated.
* If the does not method declare `throws SQLException` exception translation to an UncheckedSQLException will happen.
* If the does not method declare `throws SQLException` exception and Spring is present translation will happen using Spring `DataAccessException` hierarchy.