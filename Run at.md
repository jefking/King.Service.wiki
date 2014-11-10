### Use Case
The reason for the run at task is so that you can run a task at a specified time daily on one machine. You can specify the hour or minute (of the hour) you want it to run at.

### Dependency
See [Coordinated Task](https://github.com/jefking/King.Service/wiki/Coordinated)

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/OnceDaily.cs)
#### [Run At](https://github.com/jefking/King.Service/blob/master/King.Service/RunAtTask.cs)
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