#### Use Case
The recurring task is the base task, using a timer it will call the run method at the interval you set.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/King.Service.Demo/Tasks/Recurring.cs)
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