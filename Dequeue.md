### Use Case
Use the Dequeue classes to simplify your implementation of dequeuing; providing you with standard error handling and message handling.

There are two actors for you to think about, the dequeue class which handles the actual dequeuing and deserialization from the queue; and secondly a simple processing class to handle what you would like to do with the dequeued model.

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