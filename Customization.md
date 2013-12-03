The Harvester is using Spring [Dependency Injection](http://docs.spring.io/spring/docs/3.2.4.RELEASE/spring-framework-reference/html/overview.html#overview-dependency-injection) to wire the whole application.

By implementing the proper interface, you can easily change a component of a specific step or even create you own step that could be used in the current architecture.


**Example:**

Read Darwin Core data from another database (instead of an archive).

1) Create a new Reader
```java
public class MyDarwinCoreItemReader implements ItemReaderIF<OccurrenceRawModel>{
//use the current OccurrenceMapper if you are using DarwinCore terms as columns name, otherwise simply create a new mapper to match your columns. 
private ItemMapperIF<OccurrenceRawModel> mapper = new OccurrenceMapper();
...
@Override
public OccurrenceRawModel read(){
	//your code 	
	return mapper.mapElement(properties);
}
...
}
```

2) Create a new Job

Create a job similar to ImportDwcaJob but do not want to use Darwin Core Archive related tasks.
```java
public class ImportDwcFromMyDBJob extends AbstractProcessingJob{
	@Autowired
	private ItemTaskIF cleanBufferTableTask;
	
	@Autowired
	private ProcessingStepIF streamDwcContentStep;
	
	@Autowired
	private ItemTaskIF checkProcessingCompletenessTask;
...
}
```

3) Adjust the dependency

Changed the class `ProcessingConfig` so the object created when a class ask for a `dwcItemReader`.
```java
	@Bean
	public ItemReaderIF<OccurrenceRawModel> dwcItemReader(){
		return new MyDarwinCoreItemReader();
	}
```

This is a simplified version to demonstrate the ability to customize the harvester. You should create your own configuration class if you want to customize the harvester. This would ensure easier management with project updates.