Next, we'll discuss the pipeline elements. Recall that we want to deliver a stream of messages to the head of the lanes and that it forwards to the next element in the pipeline. Finally, we need a notification when all lanes have processed all messages. For that we'll create a single class capable of doing this. The following should be sufficient:
```rust
pub enum TestMessage {
    // TestData has a single parameter, as a tuple
    TestData(usize),
    // AddSender can be implemented to push a sender onto a list of senders
    AddSender(TestMessageSender),
    // Notify, is setup for a notification via TestData, where usize is a message count
    Notify(TestMessageSender, usize),
}
```
A TestMessageSender is going to be different for each experiment. While it could be generic, this seems like a better approach:
```rust
pub enum TestMessageSender {
    StdMsgSender(std::sync::mpsc::SyncSender<TestMessage>),
    CrossbeamSender(crossbeam::channel::Sender<TestMessage>),
    D3Sender(d3::core::machine_impl::Sender<TestMessage>),
    TokioSender(tokio::sync::mpsc::Sender<TestMessage>),
    FlumeSender(flume::Sender<TestMessage>),
    AsyncCrossbeamSender(async_channel::Sender<TestMessage>),
}
```
That gives us a way to send a message, add a sender and setup a notification when the tail element receives all of the messages. We're not going to detail the implementation, if you want to see it you can find it in the repo here (to be added).
