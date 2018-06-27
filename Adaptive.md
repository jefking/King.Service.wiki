### Use Case
The adaptive task increments or decrements frequency one step at a time. When the task is run it returns either true or false which signals to step up or down. This provides scale that slowly gets faster or slower.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/King.Service.Demo/Tasks/Adaptive.cs)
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

### Frequency Samples
**Exponential**
![Adaptive Task Exponential](https://raw.githubusercontent.com/jefking/King.Service/master/Diagrams/AdaptiveExponential.png)

**Linear**
![Adaptive Task Linear](https://raw.githubusercontent.com/jefking/King.Service/master/Diagrams/AdaptiveLinear.png)

You can now [Auto-Scale](https://github.com/jefking/King.Service/wiki/Auto-Scaler) your adaptive tasks!