```java
public class TestContextInitializer implements ApplicationContextInitializer<ConfigurableApplicationContext> {
	@Override
	public void initialize(ConfigurableApplicationContext applicationContext) {
		EnvironmentTestUtils.addEnvironment(applicationContext,
				"spring.datasource.url:jdbc:h2:mem:testdb",
				"spring.datasource.driverClassName:org.h2.Driver");
	}
}

@Configuration
public class Config {
	@Bean
	public Server h2WebServer() throws SQLException {
		return Server.createWebServer("-web", "-webAllowOthers", "-webPort" , "8082").start();
	}

	@Bean
	public Server h2Server() throws SQLException {
		return Server.createTcpServer("-tcp", "-tcpAllowOthers", "-tcpPort", "9092").start();
	}
}
```

### Using SquirrelSQL using the TCP port 9092
For URL: enter: jdbc:h2:tcp://localhost:9092/mem:testdb
![](http://i.imgur.com/T5gdvm1.png)

![](http://i.imgur.com/cGaGavl.png)

### Or in browser localhost:8082 in the browser like so:
![](http://i.imgur.com/bDQEWX0.png)
