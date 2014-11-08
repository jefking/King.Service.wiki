### Use Case
You have a workload that is spikey, and want to ensure that you can maximize throughput during heavy workloads. In my years of server side work, I have learned that it is isn't usually easy to maximize a servers resources. On Azure I find that the auto-scale feature (by processor usage) isn't that useful, as my servers aren't typically CPU bound; secondly, I never use the scale by queue length feature, as my servers are working off a plethora of queues.

It is easy to visualize this by thinking of it as a matrix; you can have dequeuing processes running at a minimum time frame of 5 seconds, when they are continually running at this lower bound the only way to process more items is to add the number of dequeuers.

### [Sample Code](https://github.com/jefking/King.Service/blob/master/Worker/Scalable/DynamicScaler.cs)
#### [AutoScaler](https://github.com/jefking/King.Service/blob/master/King.Service/AutoScaler.cs)