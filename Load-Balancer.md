#  Why Load Balancer
- To meet high demand with low latency
- Within each cluster, it is essential to distribute traffic load evenly across these servers in order to utilize resources efficiently so that no single server gets overloaded

# Hardware load balancer
- Can scale only vertically
- only 1+1 high redundancy.
- High costs

# Software load balancer
- Can scale horizontally using ECMP link to router/s
- Highly programmable 
- N+1 redundency
- Deployment can scale LB based on the load or even test driven development is easy with this model as only unit of the service will be affected in case of failure.



## Challenges
- Throughput of the system should be high.
- Service must be connection persistent; that means packets belonging to the same connection should always be directed to the same service endpoint.

![](https://cdn-images-1.medium.com/max/1600/1*EJqXkaaTf8QKZZLUWjctMA.png)


