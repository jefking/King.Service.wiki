Task scheduling for Azure; use with worker roles for running background data processing tasks.
- Create a task to initialize your environment
- Create a task that runs every X amount of time per instance
- Create a task that runs every X; and when work lessens backs off to Y
- Create a task that runs every X amount of time across any number of instances
- [Example Project](https://github.com/jefking/King.Azure.BackgroundWorker/tree/master/Worker)

## NuGet
[Add via NuGet](https://www.nuget.org/packages/King.Service)
```
PM> Install-Package King.Service
```