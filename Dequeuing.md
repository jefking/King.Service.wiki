### Use Case
There are several ways to achieve dequeuing; but I would suggest looking at the Dequeue Factory. This creates the queue, and then maintains dynamic frequency, batch sizing and number of threads polling.

By using the factory, you are able to specify dynamic characteristics of the dequeuing; see the table below to understand the aspects of each priority.

| | Low | Medium | High | Definition |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Throughput | 0.2-9 | 0.5-102.4 | 8.5-800 | Approx. throughput rate (msgs per second per task) |
| Cost | $0.01-$0.02 | $0.01-$0.43 | $0.02-$21.65 | Approx. cost per month (per task) |

There is also dequeuing for Service Bus check out: [King.Service.ServiceBus](https://github.com/jefking/King.Service.ServiceBus).

### [Sample Code](https://github.com/jefking/King.Service/tree/master/Demos/King.Service.CloudService.Role/Queue)

### [Dequeue Factory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueFactory.cs)
```
public class Factory : ITaskFactory<Configuration>
{
    public IEnumerable<IRunnable> Tasks(Configuration config)
    {
        var f = new DequeueFactory("Connection String");
        return f.Dequeue<CompanyProcessor, CompanyModel>("queue-name", QueuePriority.Medium);
    }
}
```
#### Sharded Queue
```
public class Factory : ITaskFactory<Configuration>
{
    public IEnumerable<IRunnable> Tasks(Configuration config)
    {
        var f = new DequeueFactory("Connection String");
        return f.Shards<CompanyProcessor, CompanyModel>("queue-name", 10);
    }
}
```