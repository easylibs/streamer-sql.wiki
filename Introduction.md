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

#### `CREATE DATABASE`
To create a database, which is an infrequent but none the less a necessary operation for any program, we can use the following `Streamer` methods.

|**SQL**                              | **Streamer Equivalent**                        |
|-------------------------------------|------------------------------------------------|
|`CREATE DATABASE db1`                | `Streamer.createDatabase("db1")`               |
|`CREATE DATABASE IF NOT EXISTS db1`  | `Streamer.createDatabase("db1").ifNotExists()` |

**SQL**
```sql
CREATE DATABASE IF NOT EXISTS `db1`
```
**Java JDBC `Statement` Equivalent**
```java
Streamer streamer = Streamer.of(connection);

int result = streamer.createDatabase("db1")
  .ifNotExists()
  .execute();
```
**Java JDBC `PreparedStatement` Equivalent**
```java
PreparedSqlUpdate createDb = streamer.createDatabase("?")
  .ifNotExists()
  .prepare();

createDb.setNextValue("db1");
int result = createDb.execute();
```
#### `CREATE TABLE`
Another common but infrequent `SQL` operation is to create tables (and views). `Streamer` also provides a methods for building and executing the equivalent `SQL Update`.

|**SQL**                                | **Streamer Equivalent**                        |
|---------------------------------------|------------------------------------------------|
|`CREATE TABLE tb1`                     | `Streamer.createTable("tb1")`                  |
|`CREATE TABLE IF NOT EXISTS tb1` (...) | `Streamer.createTable("tb1").ifNotExists()`    |


