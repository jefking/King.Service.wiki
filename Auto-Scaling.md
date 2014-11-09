### Use Case
You have a workload that is spikey, and want to ensure that you can maximize throughput during heavy workloads. In my years of server side work, I have learned that it is isn't usually easy to maximize a servers resources. On Azure I find that the auto-scale feature (by processor usage) isn't that useful, as the servers aren't typically CPU bound; secondly, I never use the scale by queue length feature, as the servers are working off a plethora of queues.

It makes perfect sense then to do micro-scaling based on needed throughput within a server. Dequeue at a rate between 5s and 30s; and scale the dequeuer to 1-10 instances. This would mean that if there is no work, your task would be checking the queue every 30s. However, when under load your server would be processing messages at a rate of 2 per second.

It is easy to visualize this by thinking of it as a matrix; you can have dequeuing processes running at a minimum time frame of 5 seconds, when they are continually running at this lower bound the only way to process more items is to add the number of dequeuers.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Scalable/DynamicScaler.cs)
#### [AutoScaler](https://github.com/jefking/King.Service/blob/master/King.Service/AutoScaler.cs)
```
public class DynamicScaler : AutoScaler<Configuration>
{
    public override IEnumerable<IScalable> ScaleUnit(Configuration data)
    {
        yield return new AdaptiveRunner(new ScalableTask(data));
    }
}
```
Configuration allows you to pass in the data that service needs in order to run, I like to pass connection strings this way; however you can omit it if you want to.

Currently anything that extends [DynamicTask](https://github.com/jefking/King.Service/blob/master/King.Service/DynamicTask.cs) can be auto-scaled. Or if you implement the IScalable interface.