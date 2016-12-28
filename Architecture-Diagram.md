# Pros
* Service oriented back-end lets each developer choose their stack and own that feature.
* Event-based Architecture provides [simplicity when dealing with many services](https://www.thoughtworks.com/insights/blog/scaling-microservices-event-stream)

# Cons
* Slight duplication of data by having a database per service.
* Need to configure the services to feed off of the event queue.

![Architecture Diagram](http://imgur.com/MxgK2YO)