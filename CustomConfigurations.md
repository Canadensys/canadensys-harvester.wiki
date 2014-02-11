If you want to customize the Harvester, you will have to create your own configurations. The Harvester is using Spring <a href="http://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/beans.html%23beans-java">Java-based container configuration</a>.

## Configuration classes
The Harvester contains 2 types of configuration, `ProcessingConfig` and `ProcessingNodeConfig`. Those 2 types allow to start the Harvester as a [node](https://github.com/Canadensys/canadensys-harvester/wiki/Concepts#wiki-node) or a manager. Since they can both define the same object but for different purpose, they exclude each other using the `excludeFilters` option. To defined your configurations, you can extend the 2 configuration classes.

## Main classes
To bootstrap the node and manager with your configurations, you need to provide a main class like `JobInitiatorMain` or `ProcessingNodeMain` where you will set your configuration like `AnnotationConfigApplicationContext(ProcessingNodeConfig.class)`.