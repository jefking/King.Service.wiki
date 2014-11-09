If you have a simple application, or are not ready to scale onto a Worker Role you can integrate your background tasks into your Web Application.
Once you are ready to scale-out it is much more simple having all your tasks bundled like this.
```
public class MvcApplication : System.Web.HttpApplication
{
    private IRoleTaskManager<object> manager = new RoleTaskManager<object>(new Factory());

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