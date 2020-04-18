# Kotlin - Introducing Flows and Channels
> A coroutine centered around simple **suspend** functions works great when either:
   1. You need `asynchronous work` to be done, but you do not need to receive any sort of results from that work.
   2. You need `asynchronous work` to be done, and you are expecting a **`single object`** that serves as the **`result`**.\
&nbsp;
- However, there are many occasions in programming where you need a **`stream of results`**, not just a single result.
- An ordinary **suspend** function does not offer that.
- Instead, Kotlin's coroutine system offers **channels** and **flows** for stream of results.

> **Note:** Flows are still an experimental API at the moment, though they should be ready for production use very soon.

## Life is But a Stream
- Quite a bit of asynchronous work can be modeled as a no-result or single-result operations:
   - Database Transactions.
   - Web service calls.
   - Downloading or reading an image file.
   - And so on.

> Basically, anything that is transactional in nature - where each result is triggered by a distinct request - can be modeled as a no-result or single-result operation.
- However, it is also common to have a single routine needing to return a series of results over time:
   - Durable network connections, such as **`WebSockets`** or **`XMPP`**, where the server can send down content without a fresh client request.
   - GPS readings.
   - Sensor readings from accelerometers, thermometers, etc.
   - Data received from external devices via **`USB`**, **`Bluetooth`**, etc.
   - And so on.

## You're Hot and Cold
> In "programming terms", a `"hot" stream` is one where events are available on the stream regardless of whether anyone is paying attention to them.

> By contrast, a `"cold" stream` is one where events are available on the stream only when there is at least one consumer of the stream.

- The determination of whether a stream is hot or cold can depend on where you look.
- For example, if you think of GPS:
  - **`GPS satellites`** emit their signals regardless of whether any **`GPS receiver`** on Earth is powered on. Hence, the satellites have a hot stream of signals.
  - On a smartphone, the **`GPS radio`** is usually `powered down`, to save on battery. It is only `powered up` when one or more apps request **`GPS fixes`**. Hence, the GPS subsystem on a phone has a cold stream of GPS fixes, as it only tries to emit those when there is somebody interest in them.

> With Kotlin, a **`flow`** usually models a **`cold stream`**.

> A **`channel`** models a **`hot stream`**.

## Dependencies
- Channels are part of the current stable version of Kotlin.
- Flows, though, are still in pre-release state.
  - You will need a pre-release version of **`1.3.0`** of the coroutine dependencies, such as **`1.3.0-RC`**, to have access to flows.
