### Use Case
Use the Dequeue classes to simplify your implementation of dequeuing; providing you with standard error and message handling.

There are two actors for you to think about, the dequeue class which handles the actual dequeuing and de-serialization from the queue; and secondly a simple processing class to handle what you would like to do with the dequeued model.

While you have the choice to use any one of three Dequeue options; Dequeue which polls for a single message, and Dequeue Batch which polls for a specified number of messages; I would highly recommend using Dequeue Batch Dynamic, which determines the maximum batch size that it can process based on processing times.

### Classes
There are several ways to dequeue your data:
* [Dequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Dequeue.cs)
* [DequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatch.cs)
* [DequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatchDynamic.cs)
* [StorageDequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeue.cs)
* [StorageDequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatch.cs)
* [StorageDequeueBatchDynamic\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatchDynamic.cs)

Dequeue and DequeueBatch/DequeueBatchDynamic are generic; they are meant to be easily extended so that you can dequeue from any queuing source. You can see an example of this in the StorageDequeue classes, which are polling Azure Storage Queues. I have also created dequeuing for Service Bus check out: [King.Service.ServiceBus](https://github.com/jefking/King.Service.ServiceBus).

### [Sample Code](https://github.com/jefking/King.Service/tree/master/Worker/Queue)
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
#### [IProcessor](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Interfaces.cs)
```
class MyProcessor : IProcessor<Model>
{
    public Task<bool> Process(Model data)
    {
        // Process/store model here
        return Task.FromResult<bool>(true);
    }
}
```