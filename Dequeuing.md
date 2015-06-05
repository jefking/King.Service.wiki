### Use Case
Use the Dequeue classes to simplify your implementation of dequeuing; providing you with standard error and message handling.

There are two actors for you to think about, the dequeue class which handles the actual dequeuing and de-serialization from the queue; and secondly a simple processing class to handle what you would like to do with the dequeued model.

There are several ways to achieve dequeuing; but I would suggest looking at the Storage Dequeue Factory. This creates the queue, and then maintains dynamic frequency, batch sizing and number of threads polling. It is slightly more work to setup but the benefits are huge.

By using the factory, you are able to specify dynamic characteristics of the dequeuing; see the table below to understand the aspects of each priority.

| | Low | Medium | High | Definition |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Min/Max threads | 1/2 | 2/5 | 2/10 | Thread count |
| Messages in queue | 1000 | 100 | 10 | When threshold is reached +/- threads |
| Min/Max time (s) | 15/180 | 7/90 | 1/15 | Timing to poll queue |
| Check scale every (m) | 4 | 2 | 1 | Frequency to check scale |
| Back-off strategy | Linear | Exponential | Linear | The timing strategy for +/- frequency |
| Batch size | Dynamic | Dynamic | Dynamic | Number of items to dequeue is based on duration of process |

### Classes
There are several ways to dequeue your data:
* [Dequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Dequeue.cs)
* [DequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatch.cs)
* [DequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatchDynamic.cs)
* [DequeueFactory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueFactory.cs)
* [StorageDequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeue.cs)
* [StorageDequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatch.cs)
* [StorageDequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatchDynamic.cs)

Dequeue and DequeueBatch/DequeueBatchDynamic are generic; they are meant to be easily extended so that you can dequeue from any queuing source. You can see an example of this in the StorageDequeue classes, which are polling Azure 

Storage Queues. I have also created dequeuing for Service Bus check out: [King.Service.ServiceBus](https://github.com/jefking/King.Service.ServiceBus).

### [Sample Code](https://github.com/jefking/King.Service/tree/master/Worker/Queue)

### [Storage Dequeue Factory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageQueueAutoScaler.cs)
#### [Setup](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Model/QueueSetup.cs)
```
public class Setup : QueueSetup<Model>
{
    public override IProcessor<Model> Get()
    {
        return new MyProcessor();
    }
}
```
#### [Factory](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueFactory.cs)
```
public class Factory : ITaskFactory<Configuration>
{
    public IEnumerable<IRunnable> Tasks(Configuration config)
    {
        var f = new StorageDequeueFactory<Model>();
        var setup = new Setup()
        {
            ConnectionString = config.ConnectionString,
            Name = config.Name,
            Priority = QueuePriority.Medium,
        };
            
        foreach (var t in f.Tasks(setup))
        {
            yield return t;
        }
    }
}
```
#### [Storage Dequeue](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeue.cs)
```
class MyDequeue : StorageDequeue<Model>
{
    public MyDequeue(string connectionString)
        : base("queue", connectionString, new MyProcessor())
    {
    }
}
```
#### [Storage Dequeue Batch](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatch.cs)
```
class MyDequeue : StorageDequeueBatch<Model>
{
    public MyDequeue(string connectionString)
        : base("queue", connectionString, new MyProcessor(), 10)
    {
    }
}
```
#### [Storage Dequeue Dynamic Batch Size](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatchDynamic.cs)
```
class MyDequeue : StorageDequeueBatchDynamic<Model>
{
    public MyDequeue(string connectionString)
        : base("queue", connectionString, new MyProcessor())
    {
    }
}
```