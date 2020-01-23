## Update helloworld.proto
Added `interval` and `message_size` fields:
```
message RepeatHelloRequest {
  string name = 1;
  int32 count = 2;
  int32 interval = 3;
  int32 message_size = 4;
}
```

Other changes: https://github.com/rocos-yishi/grpc-web/commit/4118fb6fa436b56800bc8dc89cbb77fc06955637


## Test

Run `server.js` as grpcServer

Run docker for Envoy proxy

Run `client.js` as grpc-web tester.

After running as default setting:

```
streamRequest.setCount(1000);
streamRequest.setInterval(100);  // in ms
streamRequest.setMessageSize(100); // in KB
```

Open Chrome **Performance monitor**, you will see below results:

