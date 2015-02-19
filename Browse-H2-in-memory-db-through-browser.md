```java
public class TestContextInitializer implements ApplicationContextInitializer<ConfigurableApplicationContext> {
	@Override
	public void initialize(ConfigurableApplicationContext applicationContext) {
		EnvironmentTestUtils.addEnvironment(applicationContext,
				"spring.datasource.url:jdbc:h2:mem:test",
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
		return Server.createTcpServer("-tcp", "-tcpAllowOthers", "-tcpPort", "9092");
	}
}
```

Then just go to localhost:8082 in the browser like so:
![](http://i.imgur.com/bDQEWX0.png)
