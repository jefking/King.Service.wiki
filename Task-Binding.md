# Binding
Create classes that can be bound to, when the tasks are being loaded up.

## Factory
Add the Task Finder Factory to your Role Task Manager, to emit tasks based on the attributes placed on your code. Note that the Configuration class below should be a class within the dll/exe that you have attribute based tasks in.
```
new RoleTaskManager<Configuration>(new TaskFinderFactory<Configuration>());
```

## Initialization
If you have code that you want to run once on load, this is the easiest way to get that code to fire once.
```
[Initialize]
public void InitializeDataStore()
{
    Trace.TraceInformation("Initialize.");
}
```

## Runs Every
This is a recurring task that will happen every X number of seconds.
```
[RunsEvery()]
public void Recurring()
{
    Trace.TraceInformation("Working.");
}
```

## Dyanmic
This is for tasks which will change their frequency depending on if work was done. When work is consistent they will run at the fastest; if there is no work being done, they will gradually back off.
```
[RunsBetween()]
public bool Dynamic()
{
    var random = new Random();
    var workWasDone = (random.Next() % 2) == 0;

    Trace.TraceInformation("Work was done: {0}", workWasDone);

    return workWasDone;
}
```