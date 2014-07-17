### Use Case
The reason for the Coordinated Task class is so that you can have tasks that run once per X amount of time, even if you scale your instances to have more than one.

An early usage for this was setting up a backup where we would back up the data once every night, and did not want to have multiple processes backing up at the same time.

### [Sample Code](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/Coordinated.cs)
#### [Coordinated Task](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/CoordinatedTask.cs)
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