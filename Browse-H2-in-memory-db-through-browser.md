```java
@Bean
	public Server h2WebServer() throws SQLException {
		return Server.createWebServer("-web", "-webAllowOthers", "-webPort" , "8082").start();
	}

	@Bean
	public Server h2Server() throws SQLException {
		return Server.createTcpServer("-tcp", "-tcpAllowOthers", "-tcpPort", "9092");
	}
```

Then just go to localhost:8082 in the browser like so:
![](http://i.imgur.com/bDQEWX0.png)
