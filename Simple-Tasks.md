#### Use Case
The task manager is a simple thread management class, where a thread is executed every X amount of time. A perfect usage is for de-queuing data; and the processing it. Secondly, I use this extensively for pulling data and storing objects in json files on blob storage.

### [Sample Code](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/Task.cs)
#### [Repetitive Task](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/TaskManager.cs)
```
class MyTask : TaskManager
{
	public override void Run()
	{
		//Process background work here.
	}
}
```