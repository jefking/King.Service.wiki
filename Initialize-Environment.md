One of the best pieces of this framework is to enable you to isolate the creation of the resources that you need when your application loads up. A series of classes help you build your storage story easily and quickly.

### Table Storage
Initialize Table; creates table if it doesn't already exist
```
var table = new TableStorage("table", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(table));
```
***

### Queue
Initialize Queue; creates queue if it doesn't already exist
```
var queue = new Queue("queue", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(queue));
```
***

### Container (Blob)
Initialize Queue; creates queue if it doesn't already exist
```
var container = new Container("container", "UseDevelopmentStorage=true;");
tasks.Add(new InitializeStorageTask(container));
```