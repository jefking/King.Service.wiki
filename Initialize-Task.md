## Use Case
## Sample Code
### [Initialization Task](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/InitTask.cs)
```
class MyTask : InitializeTask
{
	public override void Run()
	{
		//Initialize one time resource.
	}
}
```