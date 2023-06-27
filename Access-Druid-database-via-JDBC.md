The [Druid](https://druid.apache.org/blog/2014/04/15/intro-to-pydruid.html) database can be accessed via 
[JDBC](https://www.javatpoint.com/java-jdbc). To do so, it is recommended to use 
[Avatica JDBC driver](https://calcite.apache.org/avatica/downloads/).
We then use the connect string ``jdbc:avatica:remote:url=http://BROKER:8082/druid/v2/sql/avatica/``.

Please note that **JDBC uses Java**.
Thus, we can use the subsequent code to connect to Druid:
```java
// Connect to /druid/v2/sql/avatica/ on your Broker.
String url = "jdbc:avatica:remote:url=http://localhost:8082/druid/v2/sql/avatica/";

// Set any connection context parameters you need here
// Or leave empty for default behavior.
Properties connectionProperties = new Properties();

try (Connection connection = DriverManager.getConnection(url, connectionProperties)) {
  try (
      final Statement statement = connection.createStatement();
      final ResultSet resultSet = statement.executeQuery(query)
  ) {
    while (resultSet.next()) {
      // process result set
    }
  }
}
```