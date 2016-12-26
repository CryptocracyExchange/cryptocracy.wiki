# Pros
* Service oriented back-end lets each developer choose their stack and own that feature.
* Event-based Architecture provides [simplicity when dealing with many services](https://www.thoughtworks.com/insights/blog/scaling-microservices-event-stream)

# Cons
* Slight duplication of data by having a database per service.
* Need to configure the services to feed off of the event queue.

![Architecture Diagram](https://lh6.googleusercontent.com/P4TwEuO9kDDA7kaPiBPM9NUvAw8T6Pfd59eWgw0eO0x2ZnCcfetNffg3QB8d0DIXIIsMqSv3zBabDw=w2560-h1406-rw)