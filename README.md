# market-feed-handler
Built a C++20 feed handler that reconstructs order books from binary UDP multicast data and recovers missed events via TCP replay. Uses a lock-free SPSC queue and preallocated storage. Processed 388K events/s at 5.7 µs median latency on Linux loopback.
