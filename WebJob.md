If you have a simple Web App or API App, then you can fire up a WebJob and have background tasks working on your web server (in Azure).

## [Sample Code](https://github.com/jefking/King.Service/tree/master/Demos/King.Service.WebJob)
```
class Program
{
    static void Main()
    {
        var manager = new RoleTaskManager<object>(new Factory());
        manager.OnStart(config);
            
        var host = new JobHost();
        manager.Run();
            
        host.RunAndBlock();

        manager.OnStop();
    }
}
```