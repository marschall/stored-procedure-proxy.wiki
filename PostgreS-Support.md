While we do support PostgreS we're currently limited by the fact that pgjdbc [does not properly implement JDBC 4.2](https://github.com/pgjdbc/pgjdbc/pull/813). This means among other things that JSR-310 / Java Date and Time API is not supported with pgjdbc.

Nevertheless we support more efficient ways of binding arrays.