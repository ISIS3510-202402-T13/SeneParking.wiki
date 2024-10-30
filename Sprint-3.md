## 1. Design solutions with eventual connectivity strategies and argue your choices. You must describe which eventual connectivity scenarios are you going to manage. Moreover, you should describe your eventual connectivity scenarios and show how the app behaves on them.

### a. Multi-Threading/Concurrency Strategy
The parking reservation feature implemented uses a Concurrent Validation Strategy utilizing multiple background threads to efficiently process reservation requests. This strategy was chosen because making a parking reservation requires several independent validations - checking spot availability, processing payment information, and verifying user credentials - which traditionally would be performed sequentially, creating unnecessary delays and a poor user experience.

Instead of performing these validations one after another, our strategy leverages Swift's Combine framework and dispatch queues to execute these operations concurrently on separate background threads. While the main thread remains responsible for the user interface, keeping the app responsive, multiple background threads simultaneously handle the intensive validation tasks. This approach significantly reduces the total processing time - what would typically take three or more seconds sequentially can be completed in just over a second, as the total time becomes only as long as the slowest individual validation.

The strategy uses a publisher-subscriber pattern where each validation task is treated as an independent publisher. These publishers are then combined using Combine's CombineLatest3 operator, allowing us to wait for all validations to complete before proceeding with the reservation. This approach not only improves performance but also provides better error handling, as failures in any validation process can be immediately reported back to the user without waiting for other operations to complete.

To maintain thread safety, all UI updates are explicitly dispatched back to the main thread using DispatchQueue.main, while the heavy lifting of data processing and network communications happens on background threads with userInitiated quality of service. This separation ensures that the app remains responsive during the entire reservation process, allowing users to cancel their reservation attempt or interact with other parts of the app while the validations are being processed.

This concurrent validation strategy is particularly valuable in a real-world context where these operations would involve actual network calls, database queries, and payment processing systems, each with their own latencies and potential points of failure. The strategy's design allows for easy extension with additional validation steps or processes without significantly impacting the overall performance or user experience, making it a robust solution for handling complex, multi-step operations in mobile applications.

### b. Local Storage Strategy
### c. Eventual Connectivity Strategy
### d. Caching strategy

## 2. Implemented Features

## 3. Implemented Business Questions

## 4. Ethics


