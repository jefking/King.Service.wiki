## Get Started
### [Initialize Tasks](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/Factory.cs)
Add all of your tasks into the Task Factory for the Role Task Manager to run.
```
class Factory : TaskFactory
{
    public override IEnumerable<IRunnable> Tasks(object passthrough)
    {
        var tasks = new List<IRunnable>();
        // Initialization Task(s)
        tasks.Add(new InitTask());

        //Task(s)
        tasks.Add(new Task());

        return tasks;
    }
}
```
### [Worker Role](https://github.com/jefking/King.Azure.BackgroundWorker/blob/master/Worker/WorkerRole.cs)
Role Task Manager needs to be run in your worker role.
```
public class WorkerRole : RoleEntryPoint
{
    private RoleTaskManager manager = new RoleTaskManager(new Factory());

    public override void Run()
    {
        this.manager.Run();

        base.Run();
    }

    public override bool OnStart()
    {
        return this.manager.OnStart();
    }

    public override void OnStop()
    {
        this.manager.OnStop();

        base.OnStop();
    }
}
```
* not ready to run a Worker Role? Run your services as part of your [Web Site](https://github.com/jefking/King.Azure.BackgroundWorker/wiki/Global.asax).