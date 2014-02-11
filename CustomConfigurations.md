If you want to customize the Harvester, you will have to create your own configurations.

## Configuration classes
The Harvester contains 2 types of configuration, `ProcessingConfig` and `ProcessingNodeConfig`. Those 2 types allow to start the Harvester as a node or a manager. Since they can define the same object but for different purpose, they exclude each other using the `excludeFilters` option.