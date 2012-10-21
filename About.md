**[STOMP](http://stomp.codehaus.org/Home)** (Streaming Text Orientated Messaging Protocol) is a simple and lightweight protocol that resembles HTTP.  It provides a publisher/subscriber protocol that forms the basis for any number of message queuing architectures.

Here are just a few examples of how one might use STOMP (and CoilMQ):
* Implement a distributed worker pool where workers subscribe to STOMP _queues_ for tasking.
* Subscribe to STOMP _topics_ from Flash clients and push broadcast messages from a web application to implement server push.
* Use _queues_ (or _durable topics_, which CoilMQ doesn't yet provide) to support message passing in applications that may need to also work offline.
* etc.

**CoilMQ** is a simple, configurable STOMP message broker (aka STOMP server) written in Python.  CoilMQ is inspired by the simple designs of the Ruby [stompserver project](http://rubyforge.org/projects/stompserver/).

The theme here is _simple_ and _lightweight_ messaging.  People looking for enterprise-grade messaging will probably want to look at more advanced protocols and more established brokers.  On the other hand, if you need something that's simple to implement (and debug) in your project, STOMP may just be the protocol for you.  (And CoilMQ can help you get there.)

# Other Projects

Check out these other Python message broker options:
* [MorbidQ](http://morbidq.com/) - A Python message broker that is built on Twisted. YMMV.
* [Sprinkle](http://www.thuswise.org/sprinkle/) - Another Python broker.  Not sure if it's being actively maintained.

If you need a high-performance broker, you may wish to take a look at one of these projects:
 * [ActiveMQ](http://activemq.apache.org/)
 * [RabbitMQ](http://www.rabbitmq.com/)