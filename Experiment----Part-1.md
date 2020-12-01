We're going to start with running a simple experiment, which later we can run through bench. The idea is to make things as consistent as possible across the various experiments. We want to control the number of elements in the pipeline, the number of lanes, and the number of messages flowing through them. Something like this:
```rust
// Count of elements in a single daisy chain.
const PIPELINE_COUNT: usize = 10;
// Count of parallel daisy chains
const LANE_COUNT: usize = 4000;
// Count of messages to send into each lane
const MESSAGE_COUNT: usize = 100;
// Count of how many times to inject messages into the lanes
const ITERATIONS: usize = 5;
```
ITERATIONS is useful during early experimentation. Eventually, we'll let bench control that.

Next, there are 3 parts to the experiment, setup, teardown and running a single iteration. This trait would seem to serve us well.
```rust
trait DaisyChain {
    fn setup(&mut self, pipeline_count: usize, lane_count: usize, message_count: usize);
    fn teardown(&mut self);
    fn run(&mut self);
}
```

This allows us to create a driver, which use a single technique for sending and receiving messages. So, for a given driver, the experiment would look like this:
```rust
    let mut driver = Driver::default();
    driver.setup(PIPELINE_COUNT, LANE_COUNT, MESSAGE_COUNT);
    for _ in 1..=ITERATIONS {
        let start = std::time::Instant::now();
        driver.run();
        let elapsed = start.elapsed();
        println!("driver completed in {:#?}", elapsed);
    }
    driver.teardown();
```
A quick bit of generic code turns this into something simpler.
```rust
fn experiment<T: Default + DaisyChain>(mut driver: T) {
    driver.setup(PIPELINE_COUNT, LANE_COUNT, MESSAGE_COUNT);
    for _ in 1..=ITERATIONS {
        let start = std::time::Instant::now();
        driver.run();
        let elapsed = start.elapsed();
        println!("{} completed in {:#?}", driver.name(), elapsed);
    }
    driver.teardown();
}
```
Ya, we added a name() method to our trait, rather than passing the name as a parameter. So, calling the experiment got simpler.
```rust
experiment(Driver::default());
```
Of course, we'll use the traits in the bench, but this allows us to quickly get some relative performance numbers. So, what should we experiment with? Certainly, we'll look at tokio, and flume w/ tokio and async-std. I haven't found an async-crossbeam, but we can try crossbeam with select. Each select group would become a slice of a lane, with 4000 lanes and 10 elements it would be 10 threads.