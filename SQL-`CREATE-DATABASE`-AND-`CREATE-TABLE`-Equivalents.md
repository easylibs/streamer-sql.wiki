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


