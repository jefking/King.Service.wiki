### Use Case
The initialize task will run once; this is perfect for setting up your compute environment, like creating a queue to ensure that it is available.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/King.Service.Demo/Tasks/InitTask.cs)
#### [Initialization Task](https://github.com/jefking/King.Service/blob/master/King.Service/InitializeTask.cs)
```
class MyTask : InitializeTask
{
	public override void Run()
	{
		//Initialize one time resource.
	}
}
```

Check out the [Azure Storage](https://github.com/jefking/King.Service/wiki/Initialize-Azure-Storage) initialize tasks!