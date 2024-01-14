

In Flutter:
***
https://medium.com/@kamal.lakhani56/future-vs-stream-flutter-1f5f9382504b#:~:text=A%20stream%20is%20a%20sequence,some%20time%20in%20the%20future.

Streams :
> 
1. Streams are a powerful and flexible mechanism for handling asynchronous data.
2. A stream is a sequence of asynchronous events, and it allows you to react to a sequence of values or events over time. 
3. This is particularly useful for handling user input, network responses, and other asynchronous operations.

Future :
>
1. A Future represents a single value either an error or data that (delivers asynchronously ) will be available at some time in the future. 
2. It is used for asynchronous programming, similar to streams.
3. However, unlike streams, futures represent a single value or error rather than a sequence of events.
4. Future has 3 states Uncompleted, Completed with value and Completed with an error.

FutureBuilder -> is a widget that comes with the Flutter SDK.
FutureBuilder has a future and builder method, and it automatically rebuilds its children when the Future completes.
- It does that by calling its builder method which takes a context and a snapshot of the current State of the Future.
- We can check the snapshot to see if the Future is completed with an error and report it using hasError property.
- We can check the hasData property to see if it is completed with a value.