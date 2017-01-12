The following features are not supported:

* more than one out parameter
* in out parameters
* `java.util.Date` or `java.util.Calendar`, because JDBC doesn't support it
* `BigInteger`, because JDBC doesn't support it
* `ZonedDateTime`, because JDBC doesn't support it
* default methods, because Java interface proxies get called for default methods as well and there is no way to call the original default method
* advanced data types like
 * structs
 * user defined data types
 * record types
 * nested tables
 * table-valued parameters 
 * …