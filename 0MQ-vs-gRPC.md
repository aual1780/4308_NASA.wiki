ZeroMQ is a light-weight message passing framework, whereas gRPC is a remote procedure calling framework. It's a little challenging to compare these two frameworks. Mostly because my knowledge of them is pretty limited, but also the way they function is fundamentally different. 

### gRPC  [https://grpc.io/docs/what-is-grpc/introduction/](https://grpc.io/docs/what-is-grpc/introduction/)

1. gRPC allows you to define messages and services through protocol buffers. The code for the services will be auto-generated for you based on the protocol buffer file you create. We can then import this code and use it to send messages back and forth between processes.
2. Uses protocol buffers out of the box, but you can optionally use other formats such as JSON. 
3. Basically works like a webserver, uses HTTP, and follows the request-reply architecture. This works perfectly for our use case (make a request to ParSPICE and get a reply). [https://grpc.io/docs/what-is-grpc/core-concepts/](https://grpc.io/docs/what-is-grpc/core-concepts/)
4. Is fast enough for our use case. (Thousands of messages per second) [https://bbengfort.github.io/observations/2017/09/04/message-throughput.html](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### ZeroMQ  [https://zeromq.org/get-started/](https://zeromq.org/get-started/)
1. ZeroMQ is a socket-like messaging library, with library calls like connect(), bind(), send(), recv() to pass messages between. It works at a lower level of the network stack than gRPC does.
2. Does not use protocol buffers or any data serialization tool out of the box. But again lets you include your own serialization scheme. So you could use protocol buffers, but we could also use JSON or msgpack if we wanted. [https://zeromq.org/messages/](https://zeromq.org/messages/)
3. Gives you an option of using tcp, udp, ipc, inproc, shared memory, and other types of protocols. Allows you to create other types of network architectures including request-response, pub-sub, pipeline (fan-out and fan-in), and more. It also lets you mix and match different patterns, allowing you to create some interesting network architectures. (link docs here)
4. 0MQ has a higher throughput and lower latency (is faster). This is because it doesn't have to establish an HTTP connection, which has a higher overhead compared to what 0MQ uses (TCP or IPC). [https://bbengfort.github.io/observations/2017/09/04/message-throughput.html](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### Summary
To me, using 0MQ has a higher 'coding overhead' to get up and running whereas in gRPC we can compile the protobuf and use the created services in our code very quickly.