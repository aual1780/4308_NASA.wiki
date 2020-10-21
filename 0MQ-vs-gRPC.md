ZeroMQ is a light-weight message passing framework, whereas gRPC is a remote procedure calling framework. It's a little challenging to compare these two frameworks. Mostly because my knowledge of them is pretty limited, but also the way they function under the hood is fundamentally different. 

### gRPC  [https://grpc.io/docs/what-is-grpc/introduction/](https://grpc.io/docs/what-is-grpc/introduction/)

1. gRPC allows you to define messages and services through protocol buffers. The code for the services will be auto-generated for you based on the protocol buffer file you create. We can then import this code and use it to send messages back and forth between processes.
2. Uses protocol buffers out of the box, but you can optionally use other formats such as JSON. 
3. Basically works like a webserver, uses HTTP, and follows the request-reply architecture. This works perfectly for our use case (make a request to ParSPICE and get a reply). [https://grpc.io/docs/what-is-grpc/core-concepts/](https://grpc.io/docs/what-is-grpc/core-concepts/)
4. Is fast enough for our use case. (Thousands of messages per second) [https://bbengfort.github.io/observations/2017/09/04/message-throughput.html](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### ZeroMQ  [https://zeromq.org/get-started/](https://zeromq.org/get-started/)
1. ZeroMQ is a socket-like messaging library, with library calls like connect(), bind(), send(), recv() to pass messages between processes. It works at a lower level of the network stack than gRPC does.
2. Does not use protocol buffers or any data serialization tool out of the box. But again lets you include your own serialization scheme. So you could use protocol buffers, but we could also use JSON or msgpack if we wanted. [ZeroMQ message docs](https://zeromq.org/messages/)
3. Gives you an option of using tcp, udp, ipc, inproc, shared memory, and other types of protocols. Allows you to create other types of network architectures including request-response, pub-sub, pipeline (fan-out and fan-in), and more. It also lets you mix and match different patterns, allowing you to create some interesting network architectures. [ZeroMQ socket API](https://zeromq.org/socket-api/), [ ZeroMQ Sockets and Patterns](https://zguide.zeromq.org/docs/chapter2/)
4. 0MQ has a higher throughput and lower latency (is faster). This is because it doesn't have to establish an HTTP connection, which has a higher overhead compared to what 0MQ uses (TCP or IPC). [Performance benchmarks of gRPC and ZeroMQ](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### Summary
Both of these libraries are extremely performant and easy to learn. So I believe both of these libraries are capable of accomplishing the task we are set out to complete. That being said, I think we should go with gRPC for the time being, since we already have a good prototype implemented with gRPC. It would probably be worthwhile to design a system architecture that would allow us to easily replace the messaging framework we are using. That way we could backtrack and replace gRPC with another messaging framework that fits our needs better. By the way, there are a plethora of messaging frameworks to choose from, here is a small list:
* ZeroMQ
* gRPC
* RabbitMQ
* Akka (made specifically for concurrency and distributed systems on the JVM)
* Kafka 