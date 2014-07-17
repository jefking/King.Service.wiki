### Use Case
If you need to initialize a piece of your environment with some code that runs once during the start-up of an instance.

### [Sample Code](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/InitTask.cs)
#### [Initialization Task](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/InitializeTask.cs)
```
class MyTask : InitializeTask
{
	public override void Run()
	{
		//Initialize one time resource.
	}
}
```