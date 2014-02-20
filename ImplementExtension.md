How to handle a specific DarwinCore extension with the Harvester.

## DataModel
You will need to create your own data model to hold the data of the DarwinCore extension. This model should be ready to be used with Hibernate and your database schema should be modified in accordance of the model.

## Mapper
When a line is read in the extension the Harvester needs to know how to map it to your model. This should be defined in a implementation of ItemMapperIF<YourDataModel> or by using an instance of DefaultBeanMapper.

## GenericStreamStep
This step is used to 'stream' the content of your DarwinCore extension to the JMS messaging system. You will use a 'DwcaExtensionReader', the previously defined mapper and the regular JMS writer.

## GenericAsyncStep/GenericAsyncProcessingStep
This step will be used to write the object to the database once received through the messaging system.
You will need to decide if you want to process the content of the extension. GenericAsyncProcessingStep will allow you to add a ItemProcessorIF to transform one object (normally the raw object) into another one (normally the processed object). If no processing is required, you can simply extends GenericAsyncStep. To write the received data to your database, you can use the GenericHibernateWriter writer.

## Register your AsyncStep
Once created, the asynchronous step must be register to the `JMSConsumer` who will received all the JMS messages. For now, the only way to achieve that is to add your step to the `ProcessingNodeMain` class using the `additionalMessageHandler` mechanism. Simplification of this process is planned.

## Linking all the components
Now we need to link all the previous components together. We will use Dependency Injection (DI) since it will allow us to reuse some components. To create you configuration object, see [Custom Configurations](https://github.com/Canadensys/canadensys-harvester/wiki/CustomConfigurations).

Add the dependencies to your steps. The easiest way to achieve that is to overwrite the setters with an `@Autowired` annotation. Here is a example for the extension streaming step:
```java
@Autowired
@Qualifier("myExtensionWriter")
public void setWriter(ItemWriterIF<T> writer){
	super.setWriter(writer);
}
```
This tells Spring to look for a bean called myExtensionWriter in our configuration object.

Then, in your configuration object you can declare something like:
```java
@Bean(name="myExtensionWriter")
public ItemWriterIF<MyExtensionDataModel> myExtensionWriter(){
	return new GenericHibernateWriter<MyExtensionDataModel>();
}
```
