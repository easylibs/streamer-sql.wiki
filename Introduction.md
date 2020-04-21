`Streamer SQL` is a java SQL wrapper around `JDBC` implementation. It aids in creating SQL queries with no fuss. All the results are available as java `Streams`. All the major SQL operations are supported.

## SQL equivalents in `Streamer` API
It is pretty easy and self explanatory how to use a `Streamer` object to perform most of the normal `SQL` operations. The only difference is you do not have to write to JDBC specification and deal easily with data through Java `Streams`. `SQL` writing is still involved, but to a much lesser extent and its easier from Java.

|**SQL**           |**Streamer Equivalent**|
|------------------|-----------------------|
|`CREATE DATABASE` | `createDatabase()`    |
|`CREATE TABLE`    | `createTable()`       |
|`INSERT`          | `insert()`            |
|`DELETE`          | `delete()`            |
|`UPDATE`          | `update()`            |
|`SELECT`          | `query()`             |

### SQL Streamer Equivalent Examples
Lets start out with some basic examples of above operations.

To use a streamer, here is a basic outline of what is needed to get started
1. Need an active `java.sql.Connection` object that is already connected to the database
1. Next we create a `Streamer` object with a static call to `Streamer.of(Connection connection)`
1. Optionally we can work in transaction more or auto-commit mode
  * Start a transaction with a call to `Streamer.beginTransaction()`
  * End a transaction with a call to `Streamer.endTransaction()`
1. Now we can make our `SQL` call using one of the `Streamer` methods
  * Here again we can build an immedate `SQL` operation or a prepared one and reuse efficiently over and over
1. Last thing to do is to `close()` the `Streamer` object which will release all resources.

### Creating a `Streamer`
All the examples are based on a `Streamer` object. The object is created using a static `Streamer.of()` factory method that takes an active `java.sql.Connection` which you should supply from your persistence driver. Most developers use `JDBC` as part of `java.sql.*` package. 

**Java `Streamer` Factory**
```java
DataSource ds = ...; // From JDBC or equivalent source
Streamer streamer = Streamer.of(ds.getConnection());
```

#### `SELECT` Data
The most common operation for any database is querying for data. We always have to look something up. So lets that here first.

|**SQL**                              | **Streamer Equivalent**                        |
|-------------------------------------|------------------------------------------------|
|`SELECT * FROM db1`                  | `Streamer.query("db1")`                        |
|`SELECT col1, col2 FROM db1`         | `Streamer.query("db1").select("col1", "col2")` |

**SQL**
```sql
SELECT col1, col2 FROM db1`
```
**Java JDBC `Statement` Equivalent**
```java
Streamer streamer = Streamer.of(connection);

streamer.query("db1")
        .select("col1", "col2")
        .forEach(System.out::println);
```
***OUTPUT***
```shell
Tuple [COL1=1, COL2="a"]
Tuple [COL1=2, COL2="b"]
Tuple [COL1=3, COL2="c"]
Tuple [COL1=4, COL2="d"]
Tuple [COL1=5, COL2="e"]
```

**Java JDBC `PreparedStatement` Equivalent**
```java
PreparedSqlQuery<Tuple> query = streamer.queryBuilder("?")
        .select("?", "?")
        .build()
        .prepare();

query.setNextValue("db1")
     .setNextValue("col1")
     .setNextValue("col2");

query.stream()
     .forEach(System.out::println);
```
#### More streams functions for `SELECT` Data
Alternatively the query is a extended stream `SqlQueryStream<T> extends Stream<T>`, which provides the additional methods such as `select()`, `where()`, `limit()`, etc, but underneath is still a java stream so we can map the results anyway we choose in the `Stream<Type>` stream.

**Java JDBC `Statement` Equivalent**
```java
1| SqlStreamer.of(connection)
2|	.query(db1)
3|	.select("col1", "col2")
4|	.where("col1 > 3")
5|	.peekSql(System.out::println)
6|	.map(tuple -> "Data: " + tuple.get(0) + " - " + tuple.get(1))
7|	.forEach(System.out::println);
```
***OUTPUT***
```shell
SELECT
    col1, col2
FROM
    db1
WHERE
    col1 > 3
Data: 4 - d
Data: 5 - e
```

Example breakdown
This time we told the streamer to supply us with the `SQL Query` which we printout using `.peekSql(System.out::println)` on line 5. This is so that we can see the `SQL
|**Line**|**Explanation**|
|:--------:|---------------|
|1|`Streamer` factory uses an existing `java.sql.Connection`
|2|Execute the query to fetch data from table `db1`
|3|Return data for only the two selected columns `col1` and `col2`
|4|The criteria `WHERE` condition to limit `col1 > 3` rows
|5|Called with the `SQL` statement and we print it out with a new line at the end
|6|This is a normal Java `Stream<Tuple>` map function to `Stream<String>` conversion
|7|A terminator function `Stream.forEach` which we print each mapped row as `String` element
