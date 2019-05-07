### Task scheduling for Azure on Windows
+ Plugs into Azure compute services
+ Auto-Scale workloads within your server
+ Tasks to initialize your environment
 + Create Azure Storage: Queues, Tables and Containers
 + Load WCF services
+ Create Tasks that Occur:
 + Every X seconds per server instance
 + Every X seconds; and lessens frequency to Y when there is no work
 + That determines the needed rate via frequency of processing tasks
 + Once, even with multiple servers
 + Runs at a specified time (resolution to the hour, or the minute) on one server
+ Dequeue from Azure Storage Queues
 + Batches of messages
 + Shards for high throughput
 + Variable timing for cost saving
+ [Service Bus](https://github.com/jefking/King.Service.ServiceBus)

### [NuGet](https://www.nuget.org/packages/King.Service)
```
PM> Install-Package King.Service
```

### CI
[![Build status](https://dev.azure.com/jefkin/oss/_apis/build/status/King.Service)](https://dev.azure.com/jefkin/oss/_build/latest?definitionId=12)

Contributions are always welcome. If you have find any issues, please report them to the [Github Issues Tracker](https://github.com/jefking/King.Service/issues).