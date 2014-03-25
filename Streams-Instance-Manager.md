Each Streams Instance is encapsulated within a Streams Instance Manager object. It is in charge of starting all Streams services for that instance. In addition, it exposes an interface `IContainerManager` which needs to be implemented by each cluster manager. Similarly, it also exposes a `Container` (internally implements `IContainer`) base class which needs to be extended by each cluster manager. Finally, the `IContainerRequest` needs to be implemented to enable a cluster manager specific representation. Collectively, these three artefacts allow the same Streams Instance Manager to work with other cluster managers, such as Apache Mesos, along with Apache YARN.

### `IContainer`

Container `State`: `NEW`, `ASSIGNED`, `DEPLOYING`, `RUNNING`, `STOPPING`, `STOPPED`

### `ServiceType`

Streams Service type: `NSR`, `SAM`, `SRM`, `SCH`, `AAS`, `SWS`, `HC`

### `IContainerRequest`

1. `long getId()`: Return the ID of the request
2. `List<String> getHost()`: Return the list of hosts on which the container must reside
3. `ServiceType getServiceType()`: Return the type of the associated Streams service
4. `setAssignedContainer(IContainer container)`: Set the container for this request
5. `String getInstanceId()`: Get the ID of the associated instance

### `IContainerManager`
The cluster manager uses the following 4 methods to:

1. `requestContainer(IContainerRequest request)`: Request a container from the cluster manager
2. `deployContainer(IContainer container)`: Deploy an assigned container
3. `stopContainer(IContainer container)`: Stop a deployed container
4. `releaseContainer(IContainer container)`: Release a container back to the cluster manager

### `IContainerManager`
The cluster manager uses the following 4 methods to:

1. `requestContainer(IContainerRequest request)`: Request a container from the cluster manager
2. `deployContainer(IContainer container)`: Deploy an assigned container
3. `stopContainer(IContainer container)`: Stop a deployed container
4. `releaseContainer(IContainer container)`: Release a container back to the cluster manager