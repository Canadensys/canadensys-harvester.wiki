The Harvester is using Spring [Dependency Injection](http://docs.spring.io/spring/docs/3.2.4.RELEASE/spring-framework-reference/html/overview.html#overview-dependency-injection) to wire the whole application.

By implementing the proper interface, you can easily change a component of a specific step or even create you own step that could be used in the current architecture.


Example:
Read Darwin Core data from another database (instead of an archive).

1) Create a new Reader
```java
public class MyDarwinCoreItemReader implements ItemReaderIF<OccurrenceRawModel>
private ItemMapperIF<OccurrenceRawModel> mapper = new OccurrenceMapper();
...
@Override
public OccurrenceRawModel read(){
	//your code 	
	return mapper.mapElement(properties);
}
```

2) Create a new Job


