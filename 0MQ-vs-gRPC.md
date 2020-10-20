### gRPC  [https://grpc.io/docs/what-is-grpc/introduction/](https://grpc.io/docs/what-is-grpc/introduction/)

1. gRPC allows you to define messages and services through protocol buffers. The code for the services will be auto generated for you based on the protocol buffer file you create. We can then import this code and use it to send messages back and forth between processes.
2. Uses protocol buffers out of the box, but you can optionally use other formats such as JSON. 
3. Basically works like a webserver, uses http, and follows the request-reply architecture. Which works perfectly for out use case (make a request to ParSPICE and get a reply). [https://grpc.io/docs/what-is-grpc/core-concepts/](https://grpc.io/docs/what-is-grpc/core-concepts/)
4. Is fast enough for our use case. (Thousands of messages per second) [https://bbengfort.github.io/observations/2017/09/04/message-throughput.html](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### ZeroMQ  [https://zeromq.org/get-started/](https://zeromq.org/get-started/)
1. ZeroMQ is a socket-like messaging library. Lower level than gRPC. A lot like the sockets API. with library calls like, connect(), bind(), send(), recv() to pass messages between.
2. Does not use protocol buffers or any data serialization tool. But again lets you include your own serialization scheme. So you could use protocol buffers, but we could also use JSON or msgpack if we wanted. [https://zeromq.org/messages/](https://zeromq.org/messages/)
3. Gives you an option of using tcp, ipc, inproc, and other types of protocols. Allows you to create other types of architectures including request- response, pub-sub, pipline (fan out - fan in) and more. It also lets you mix and match different patterns, allowing you to create some interesting network architectures. (link docs here)
4. 0MQ has a higher throughput and lower latency (is faster). This is because it doesn't have to establish an http connection, which has a higher overhead compared to what 0MQ uses (TCP or IPC). [https://bbengfort.github.io/observations/2017/09/04/message-throughput.html](https://bbengfort.github.io/observations/2017/09/04/message-throughput.html)

### Summary
To me, using 0MQ has a higher 'coding overhead' to get up and running where as in gRPC we can compile the protobuf and import the created services into our code very quickly. I think better option moving forward would be using gRPC, though both would feasibly work.1. 