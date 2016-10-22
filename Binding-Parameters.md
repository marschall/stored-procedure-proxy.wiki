The following ways to bind parameters are available:

* by index
* by index and type
* by name
* by name and type

per default in parameters are bound by index and out parameters are bound by index and type. The way to bind parameters can be changed by calling the `ProcedureCallerFactory#withParameterRegistration` method.

### Types

The JDBC types are derived from Java types. The following default mapping is used

If the default implementation is not sufficient a either a custom implementation of `TypeMapper` and be passed or the `@ParameterType` annotation or the `type` attribute on the `@OutParameter` and `@ReturnValue` annotations can be used.

Note that JDBC requires that a type is always passed when registering an out parameter.

### Names