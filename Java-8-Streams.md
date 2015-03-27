```java
import java.util.List;

import lombok.AllArgsConstructor;
import lombok.Data;

import com.google.common.collect.Lists;

public class StreamExamples {
	public static void main(String[] args) throws Exception {
		// This demonstrates before Java 8's stream
		List<Person> people = Lists.newArrayList(new Person("Alex"), new Person("Bob"), new Person("Carl"));
		List<String> names = Lists.newArrayList();
		for (Person person : people) {
			String name = person.getName();
			names.add(name);
		}
		System.out.println(names);

		// With Java 8's stream
		List<String> streamedNames = Lists.newArrayList();
		people.stream().map(Person::getName).forEach(streamedNames::add);
		System.out.println(streamedNames);
	}

	@Data @AllArgsConstructor
	public static class Person {
		public String name;
	}
}
```