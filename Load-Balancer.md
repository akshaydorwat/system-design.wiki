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

![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjQ3cfP4treAhVaFzQIHUR_BBgQjRx6BAgBEAU&url=https%3A%2F%2Fmedium.com%2F%40martinomburajr%2Fmaglev-the-load-balancer-behind-googles-infrastructure-architectural-overview-part-1-3-3b9aab736f40&psig=AOvVaw0pTqWd_TRijnbnyZ9lDxJ6&ust=1542521525302212)


