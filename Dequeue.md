### Use Case
The reason for the Dequeue classes is to simplify your implementation of dequeuing; providing you with standard error handling and message handling.

### Sample Code
#### [Storag Dequeue](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/StorageDequeue.cs)
```
    class MyDequeue : StorageDequeue<Model>
    {
        public MyDequeue(string connectionString)
            : base("queue", connectionString, new MyProcessor())
        {
        }
    }
```