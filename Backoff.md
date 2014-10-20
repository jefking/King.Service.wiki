### Use Case
The reason for exponential backoff on a task is so that you can build processes that are as active as your current needs are. The task will lessen frequency over time, if no work is being done; and then self scale when a new work comes in.

Currently the tasks will start at the minimum threshold specified and backoff to the maximum threshold; if work comes in the task will drop to the minimum threshold, and then as work lessens backoff as needed.

### [Sample Code](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/Backoff.cs)
#### [Backoff Task](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/BackoffTask.cs)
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
#### [Backoff Runs](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/King.Azure.BackgroundWorker/Interfaces.cs)
```
class MyTask : IBackoffRuns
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