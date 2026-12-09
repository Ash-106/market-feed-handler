# Market data feed handler

C++20 project for Linux and macOS that reconstructs a four-instrument, order-level book
from a binary UDP multicast feed. The demo runs a synthetic exchange, TCP
replay server, feed receiver, and book writer in one process. The exchange and
receiver communicate through real IPv4 loopback sockets.

## Build and run

Requires Linux or macOS with IPv4 multicast on loopback, a C++20 compiler,
and Make. On macOS, use Apple Clang from the Xcode Command Line Tools.
Python 3 is used by the integration checks. The integration suite has been
verified on Linux.

```sh
make
make test
./build/feed_demo clean 1000000
./build/feed_demo faults 1000000
```

The executable defaults to `faults 100000`. The `clean` mode disables fault
injection. If the UDP socket still loses packets under load, both modes can
recover them. UDP and TCP ports are assigned by the OS. The multicast group
is 239.255.42.99, with the loopback interface selected explicitly.

## Data path

```mermaid
flowchart TB
    P[Synthetic publisher] -->|UDP multicast| R[Feed receiver]
    P --> J[Preallocated replay journal]
    J --> S[TCP replay server]
    S -->|Missing sequence range| R
    R -->|SPSC ring| B[Single-writer order book]
```

- The receiver starts at sequence 1. When a live event arrives above the
  expected sequence, it requests the inclusive missing range from TCP and
  validates every replayed record before applying the held live event. A live
  sequence below the expected value is stale and gets discarded. This treats
  out-of-order arrivals as gaps immediately, which favors simple recovery over
  waiting for a possible late multicast datagram.
- The publisher ends the stream by repeatedly multicasting a high-water mark.
  That makes loss at the end detectable even if there is no later book update.
  Fault mode drops the first event, every 997th event and the final three events,
  duplicates every 127th eligible event, and sends sequence 10 after 11.
- The receiver and book writer share a bounded SPSC ring with release/acquire
  publication and 16,384 entries. A full ring applies backpressure to the
  receiver. Any resulting UDP loss is recovered through the same gap logic.
  Empty/full waits yield the CPU.
- The book uses direct-indexed order slots and dense per-symbol price ladders.
  An add creates a resting order, an execution decreases its quantity, and a
  cancel removes it. A 64-bit occupancy mask identifies the best bid and ask.
  The book supports 4,096 order IDs, four instruments, and ticks 0–63 per side.
  Prices and quantities are integers. Each order ID is unique among active orders.
- The order store, depth, queue, replay journal, and latency sample buffers
  are allocated before publication begins. The book mutation path allocates
  no memory. After timing, the demo compares all order slots and depth levels
  against a reconstruction of the original ordered fixture.

## Binary protocol

This demo uses a deliberately small synthetic protocol. All multi-byte integers
are big-endian. UDP carries one 28-byte record per datagram.

| Byte offset | Width | Field |
| --- | ---: | --- |
| 0 | 8 | Sequence, starting at 1 |
| 8 | 8 | Publisher monotonic timestamp in nanoseconds |
| 16 | 4 | Order ID |
| 20 | 4 | Quantity |
| 24 | 1 | Instrument index |
| 25 | 1 | Side, 0 for bid and 1 for ask |
| 26 | 1 | Price tick |
| 27 | 1 | Type, 1 add, 2 execute, 3 cancel, 4 watermark |

Cancel uses zero quantity and removes the remaining order. Execute may
partially or fully fill an order. Execute and cancel include the resting
order's instrument, side and tick. A watermark uses zero for all fields
except sequence and type. It carries the last event sequence and never
changes the book.

For TCP replay, the receiver sends two big-endian unsigned 64-bit values
(first and last missing sequences, inclusive). The server sends exactly
that many wire records in order. The client loops over partial TCP reads
and checks each sequence. An invalid or incomplete replay fails the run.

## Measured example

One million events per run with GCC 14.2, `-O3`, and Linux loopback in a
shared execution environment. Both final books matched the ordered reference.

| Mode | Applied events/s | Replayed | Live p50 | Live p99 | Live p99.9 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Clean | 388,341 | 0 | 5.69 µs | 1.33 ms | 4.44 ms |
| Faults | 334,684 | 1,008 | 7.92 µs | 3.86 ms | 10.23 ms |

The fault run injected 1,007 drops. It also recovered the reordered event
through TCP and discarded its late UDP copy. Replay p50/p99/p99.9 were
94.51 µs / 4.35 ms / 10.28 ms across 1,008 samples.

Throughput is applied events divided by time from the first event's publisher
timestamp to the last book apply. Per-event latency uses the same monotonic
clock and includes socket transport, waiting behind a gap, queueing, and book
mutation. Replay samples use the original publish timestamp. Setup, verification,
and sorting samples for nearest-rank percentiles occur outside the timed
interval. These figures describe the loopback workload on one shared machine.
Run several repetitions on your own Linux host before comparing machines or
implementations.

The demo starts from an empty book and keeps the full session in memory.
Live reception pauses during a synchronous replay, so a slow replay can
cause further UDP drops. The bounded instrument and price ranges, synthetic
wire format, shared-clock measurements, and in-process publisher suit a
reproducible demo. A venue integration would need its own protocol adapter,
session handling, and snapshot or resynchronization path.
