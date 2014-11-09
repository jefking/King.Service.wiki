### Use Case
The reason for having a task that determines frequency is so that you are able to keep pace with your workload, as well as saving money when processing is not needed.

Currently the tasks will start at the minimum threshold specified and get slower when there is no work to be done; however when work comes in the timing will become faster one step at a time.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Adaptive.cs)
#### [Adaptive Task](https://github.com/jefking/King.Service/blob/master/King.Service/AdaptiveTask.cs)
```
class MyTask : AdaptiveTask
{
	public override void Run(out bool workWasDone)
	{
		workWasDone = false;
		
		//Process background work here.

		//If work is done
		workWasDone = true;
	}
}
```
#### [Adaptive Runs](https://github.com/jefking/King.Service/blob/master/King.Service/Interfaces.cs)
```
class MyTask : IDynamicRuns
{
	public async Task<bool> Run()
	{
		//Process background work here.

		return true; //If work is done
	}

	public int MinimumPeriodInSeconds
	{
		get;
		private set;
	}

	public int MaximumPeriodInSeconds
	{
		get;
		private set;
	}
}
```

### Frequency
![Adaptive Task Frequency Sample](https://raw.githubusercontent.com/jefking/King.Service/master/Diagrams/Adaptive.png)

You can now [Auto-Scale](https://github.com/jefking/King.Service/wiki/Auto-Scaling) your adaptive tasks!