# What is caching
A copy of data with faster and cheaper access

# Operation supported
* GET
* SAVE
* DELETE

# Technical
- Get requests are done over UDP(any packet drop or error is considered a cache miss). Set and delete requests are done over TCP as they need to be reliable.
# Referennce
1. http://key-value-stories.blogspot.com/2015/02/memcached-internals-design.html
2. https://stackoverflow.com/questions/10558465/memcached-vs-redis/11257333#11257333
3. http://key-value-stories.blogspot.com/2015/01/redis-core-implementation.html

