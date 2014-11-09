#### Use Case
The task manager is a simple thread management class, where a thread is executed every X amount of time. A perfect usage is for de-queuing data; and the processing it. Secondly, I use this extensively for pulling data and storing objects in json files on blob storage.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Task.cs)
#### [Recurring Task](https://github.com/jefking/King.Service/blob/master/King.Service/RecurringTask.cs)
```
class MyTask : RecurringTask
{
	public override void Run()
	{
		//Process background work here.
	}
}
```