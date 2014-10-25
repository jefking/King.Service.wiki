### Use Case
The reason for the Coordinated Task class is so that you can have tasks that run once per X amount of time, even if you scale your instances to have more than one.

An early usage for this was setting up a backup where we would back up the data once every night, and did not want to have multiple processes backing up at the same time.

### Dependency
The Coordination of this task happens in Table Storage, this is where the worker roles mark the status of tasks. When a task is about to do work, the table is checked; if it is free to do the work, then the the task is done; other servers will then not do the task for the current time period.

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