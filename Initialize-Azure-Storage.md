One of the best pieces of this framework is to enable you to isolate the creation of the resources that you need when your application loads up. A series of classes help you build your storage story easily and quickly.

### [Table Storage](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/TableStorage.cs)
Initialize Table; creates table if it doesn't already exist
```
var table = new TableStorage("table", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(table));
```
***

### [Queue](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/StorageQueue.cs)
Initialize Queue; creates queue if it doesn't already exist
```
var queue = new StorageQueue("queue", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(queue));
```
***

### [Container (Blob)](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Data/Container.cs)
Initialize Queue; creates queue if it doesn't already exist
```
var container = new Container("container", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(container));
```