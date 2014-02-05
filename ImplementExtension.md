How to handle a specific DarwinCore extension with the Harvester.

## DataModel
You will need to create your own data model to hold the data of the DarwinCore extension. This model should be ready to be used with Hibernate and your database schema should be modified in accordance of the model.

## Mapper
When a line is read in the extension the Harvester needs to know how to map it to your model. This should be defined in a implementation of ItemMapperIF<YourDataModel>.

## GenericStreamStep
This step is used to 'stream' the content of your DarwinCore extension to the JMS messaging system. You will use a 'DwcaExtensionReader', the previously defined mapper and the regular JMS writer.

## GenericAsyncStep/GenericAsyncProcessingStep
This step will be used to write the object to the database once received through the messaging system.
You will need to decide if you want to process the content of the extension. GenericAsyncProcessingStep will allow you to add a ItemProcessorIF to transform one object (normally the raw object) into another one (normally the processed object). If no processing is required, you can simply extends GenericAsyncStep.

## Linking all the components
Now we need to link all the previous component together. We will use Dependency Injection (DI) since it will allow us to reuse some components.

Lets look at an example on the node configuration net.canadensys.harvester.config.ProcessingNodeConfig in the module 'canadensys-harvester-ui'.

Add the dependency to your steps. Here is a example for the extension streaming step:
```java
@Autowired
@Qualifier("resourceContactWriter")
public void setWriter(ItemWriterIF<T> writer){
	this.writer = writer;
}
```

```java
//---STEP---
@Bean(name="streamMyExtensionContentStep")
public ProcessingStepIF streamMyExtensionContentStep(){
	return new MyExtensionStreamStep();
}
```
