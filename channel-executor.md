# channel-executor
Much as the name implies, this is an executor that runs channels. It is based upon the notion that a channel is a data queue. The data is injected by one or more senders and consumed by a single receiver. The job of the executor is two-fold, it schedules and runs the consumer when the message queue transitions from empty to non-empty. It pauses execution when the consumer is unable to continue due to a blocking condition, such as a queue full.

## Goals
1. Create an executor which is at least twice as fast as tokio's bound channels. Given some benchmarks I've run, this should be possible.
2. Leverage existing crates, such as crossbeam.
3. Keep it simple to use. Assembling a pipeline should be mostly a wiring problem.
4. Use variants as a data API.

## Channel insights
A channel represents a unidirectional flow of data. One end is a Sender, the other is a Receiver. It is the responsibility of a Sender to schedule the Receiver when injecting a message into the queue. It should be possible to wrap crossbeam sender to accomplish this. The Receiver is unaware of its Receiver end. Instead, it exposes a trait which is used to inject the queued data into the Receiver.

There's a degenerate case where a receiver, in response to received data attempts to inject into downstream Receiver and is unable to. This results in a task block, however it should not block the executor from selecting another task to run. While we don't want to use green-threads (for a whole bunch of reasons), we do need a way of task switching. Alternatively, we could prioritize the execution of blocked object. What this actually represents is back-pressure in the pipeline -- one end is injecting faster than the other end can drain it.
