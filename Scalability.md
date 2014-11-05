### Scalability
By using tasks in this library you can more easily distribute your workloads across servers. Typical workloads that I prefer to put on background processes includes image manipulation, data processing, dequeuing, data analysis, message sending (i.e. email, device push notifications). 

It is important to know the nature of the data that you are handling on your web front ends; but where possible I like to just queue data from my web servers, and have a server that is handling the actual work dequeuing and storing the data. If you are able to implement this, then you will be able to have a more fault tolerant and scalable system.

It is important to note the different types of scale typically used when looking at the workloads that you have:

#### Horizontal
#### Vertical