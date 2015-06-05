### Use Case
There are several ways to achieve dequeuing; but I would suggest looking at the Dequeue Factory. This creates the queue, and then maintains dynamic frequency, batch sizing and number of threads polling.

By using the factory, you are able to specify dynamic characteristics of the dequeuing; see the table below to understand the aspects of each priority.

| | Low | Medium | High | Definition |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Throughput | 0.2-9 mps | 1.4-114 mps | 8.5-1568mps | Throughput rate (messages per second) |
| Cost | $0.01-$0.02 | $0.01-$0.09 | $0.02-$0.89 | Approximate cost per month (per server) |

### Classes
There are several ways to dequeue your data:
* [Dequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Dequeue.cs)
* [DequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatch.cs)
* [DequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatchDynamic.cs)
* [DequeueFactory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueFactory.cs)
* [StorageDequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeue.cs)
* [StorageDequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatch.cs)
* [StorageDequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatchDynamic.cs)

Dequeue and DequeueBatch/DequeueBatchDynamic are generic; they are meant to be easily extended so that you can dequeue from any queuing source. You can see an example of this in the StorageDequeue classes, which are polling Azure Storage Queues. I have also created dequeuing for Service Bus check out: [King.Service.ServiceBus](https://github.com/jefking/King.Service.ServiceBus).

### [Sample Code](https://github.com/jefking/King.Service/tree/master/Worker/Queue)

### [Dequeue Factory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueFactory.cs)
```
public class Factory : ITaskFactory<Configuration>
{
    public IEnumerable<IRunnable> Tasks(Configuration config)
    {
        var f = new StorageDequeueFactory(config.ConnectionString);
        var setup = new Setup()
        {
            Processor = () => { return new MyProcessor(); },
            Name = config.Name,
        };
            
        foreach (var t in f.Tasks(setup))
        {
            yield return t;
        }
    }
}
```