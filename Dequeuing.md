### Use Case
There are several ways to achieve dequeuing; but I would suggest looking at the Dequeue Factory. This creates the queue, and then maintains dynamic frequency, batch sizing and number of threads polling.

By using the factory, you are able to specify dynamic characteristics of the dequeuing; see the table below to understand the aspects of each priority.

| | Low | Medium | High | Definition |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Throughput | 0.2-9 | 0.5-102.4 | 8.5-800 | Approx. throughput rate (msgs per second per server) |
| Cost | $0.01-$0.02 | $0.01-$0.43 | $0.02-$21.65 | Approx. cost per month (per server) |

I have also created dequeuing for Service Bus check out: [King.Service.ServiceBus](https://github.com/jefking/King.Service.ServiceBus).

### [Sample Code](https://github.com/jefking/King.Service/tree/master/Demos/King.Service.CloudService.Role/Queue)

### [Dequeue Factory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueFactory.cs)
```
public class Factory : ITaskFactory<Configuration>
{
    public IEnumerable<IRunnable> Tasks(Configuration config)
    {
        var factSetup = new QueueSetupProcessor<CompanyProcessor, CompanyModel>()
        {
            Name = config.SlowQueueName,
        };
            
        var f = new DequeueFactory(config.ConnectionString);
        foreach (var t in f.Tasks(new [] { scalableSetup, dynamicSetup, factSetup } ))
        {
            yield return t;
        }
    }
}
```