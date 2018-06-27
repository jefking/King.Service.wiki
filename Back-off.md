### Use Case
The back off task scales back when there is no work to be done, as soon as work is done it changes its timing to the highest frequency.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/King.Service.Demo/Tasks/Backoff.cs)
#### [Backoff Task](https://github.com/jefking/King.Service/blob/master/King.Service/BackoffTask.cs)
```
class MyTask : BackoffTask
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
#### [Backoff Runs](https://github.com/jefking/King.Service/blob/master/King.Service/Interfaces.cs)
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

### Frequency Samples
**Exponential**
![Backoff Task Exponential](https://raw.githubusercontent.com/jefking/King.Service/master/Diagrams/BackoffExponential.png)

**Linear**
![Backoff Task Linear](https://raw.githubusercontent.com/jefking/King.Service/master/Diagrams/BackoffLinear.png)

You can now [Auto-Scale](https://github.com/jefking/King.Service/wiki/Auto-Scaler) your backoff tasks!