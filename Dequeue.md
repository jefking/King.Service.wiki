### Use Case
The reason for the Dequeue classes is to simplify your implementation of dequeuing; providing you with standard error handling and message handling.

### Sample Code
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