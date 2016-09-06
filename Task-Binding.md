# Binding
Create classes that can be bound to, when the tasks are being loaded up.

Factory
```
```

```
[Initialize]
public void InitializeDataStore()
{
    Trace.TraceInformation("Initialize.");
}
```

```
[RunsEvery()]
public void Recurring()
{
    Trace.TraceInformation("Working.");
}
```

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