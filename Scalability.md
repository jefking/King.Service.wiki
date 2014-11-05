### Scalability
By using tasks in this library you can more easily distribute your workloads across servers. Typical workloads that I prefer to put on background processes includes image manipulation, data processing, dequeuing, data analysis, message sending (i.e. email, device push notifications). 

It is important to know the nature of the data that you are handling on your web front ends; but where possible I like to just queue data from my web servers, and have a server that is handling the actual work dequeuing and storing the data. If you are able to implement this, then you will be able to have a more fault tolerant and scalable system.

It is important to note the different types of scale typically used when looking at the workloads that you have:

#### Horizontal
Horizontal scale refers to adding more servers to handle a given workload; if you are dequeuing data and storing it, you may find that dequeuing at a rate of 1 message per second is not keeping up with the number of items in the queue. One way to solve this would be to add more servers to give you higher throughput.

#### Vertical
Vertical scale is a term used to describe adding bigger servers to get the work done; take for example image processing where you need a lot of CPU power to crunch through the images. If you find that your servers aren't able to process enough images (throughput) fast enough, then you may need to add a higher frequency CPU (Ghz); or a computer with more CPU cores.

#### Rule of Thumb
If you can solve your data needs so that you are able to achieve linear scale rates then you are on the right track. That is to say that by scaling Vertically or Horizontally you are able to achieve increased throughput by a significant factor, without introducing bottlenecks (such as data storage). The only other piece to this is to determine what the maximum throughput your system can handle, or when would you start seeing bottlenecks? If you can determine that then you will know which direction to head in.

### Examples