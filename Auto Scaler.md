### Use Case
You have a workload that is spikey, and want to ensure that you can maximize throughput during heavy workloads. In my years of server side work, I have learned that it is isn't usually easy to maximize a servers resources. On Azure I find that the auto-scale feature (by processor usage) isn't that useful, as the servers aren't typically CPU bound; secondly, I never use the scale by queue length feature, as the servers are working off a number of varied workloads.

It makes perfect sense then to do micro-scaling based on needed throughput within a server. Dequeue at a rate of 10-60s; and maintain 1-10 instances. When there is no work your task would be checking the queue every 60s. When under load your server would be processing messages at a rate of 1 per second.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Scalable/DynamicScaler.cs)
#### [Auto Scaler](https://github.com/jefking/King.Service/blob/master/King.Service/AutoScaler.cs)
```
public class DynamicScaler : QueueAutoScaler<Configuration>
{
    public ScalableQueue()
        : base(new StorageQueue("name", "connection"))
    {
    }
    public override IEnumerable<IScalable> ScaleUnit(Configuration data)
    {
        yield return new BackoffRunner(new CompanyDequeuer(new StorageQueue("name", "connection")));
    }
}
```
Configuration allows you to pass in the data that service needs in order to run, I like to pass connection strings this way; however you can omit it if you want to.

Currently anything that extends [DynamicTask](https://github.com/jefking/King.Service/blob/master/King.Service/DynamicTask.cs) can be auto-scaled. Or if you implement the IScalable interface.