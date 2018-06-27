### Use Case
The coordinated task allows you to have a task run on one server instance at a time. An example of this is setting up a backup where you would back up data once every four hours even if you have 10 servers running your tasks.

### Dependency
The Coordination of this task happens in Azure Table Storage, this is where the worker roles mark the status of tasks.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/King.Service.Demo/Tasks/Coordinated.cs)
#### [Coordinated Task](https://github.com/jefking/King.Service/blob/master/King.Service/CoordinatedTask.cs)
```
class MyTask : CoordinatedTask
{
	public MyTask()
		: base("Storage Account Connection String")
	{
	}
	public override void Run()
	{
		//Process background work here.
	}
}
```