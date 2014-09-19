```
public class MvcApplication : System.Web.HttpApplication
{
    private RoleTaskManager manager = new RoleTaskManager(new ImageTaskFactory("UseDevelopmentStorage=true;"));

    protected void Application_Start()
    {
        //Regular application start-up

        this.manager.OnStart();
        this.manager.Run();
    }
    protected void Application_End()
    {
        this.manager.OnStop();
    }
}
```