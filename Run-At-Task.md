### Use Case
The reason for the Coordinated Task class is so that you can have a task that runs at a specified time daily on one machine.

You are able to specify the hour you want it to run at; or for more granularity you can run it on a specific minute.

### Dependency
See [Coordinated Task](https://github.com/jefking/King.Service/wiki/Coordinated)

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Coordinated.cs)
#### [Coordinated Task](https://github.com/jefking/King.Service/blob/master/King.Service/CoordinatedTask.cs)
```
class MyTask : RunAtTask
{
	public MyTask()
		: base("Storage Account Connection String")
	{
	}
	public override void Run(DateTime currentTime)
	{
		//Process background work here.
	}
}
```