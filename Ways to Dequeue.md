### Use Case
Use the Dequeue classes to simplify your implementation of dequeuing; providing you with standard error handling and message handling.

There are two actors for you to think about, the dequeue class which handles the actual dequeuing and de-serialization from the queue; and secondly a simple processing class to handle what you would like to do with the dequeued model.

### Classes
There are several ways to dequeue your data, I have built serveral classes to help you get started:
* [Dequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Dequeue.cs)
* [DequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/DequeueBatch.cs)
* [StorageDequeue\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeue.cs)
* [StorageDequeueBatch\<T\>](https://github.com/jefking/King.Service/blob/master/King.Service/Data/StorageDequeueBatch.cs)

Dequeue, and DequeueBatch are generic; they are meant to be easily extended so that you can dequeue from your queuing source. You can see an example of this in the StorageDequeue classes, which are polling Azure Storage Queues. I have also created an example for [ServiceBus](https://github.com/jefking/King.Service/blob/master/King.Service.ServiceBus/King.Service.WorkerRole/Queue/ServiceBusQueuePoller.cs).

### [Sample Code](https://github.com/jefking/King.Azure.BackgroundWorker/tree/master/Worker/Queue)
#### [Storage Dequeue](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/StorageDequeue.cs)
```
    class MyDequeue : StorageDequeue<Model>
    {
        public MyDequeue(string connectionString)
            : base("queue", connectionString, new MyProcessor())
        {
        }
    }
```
#### [IProcessor](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/Interfaces.cs)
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