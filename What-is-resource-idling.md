## `What is resource Idling`
* Espresso is a very popular testing framework that allows developers to write concise and reliable UI tests.
* Sometimes when we are writing the UI tests, We have notice that we might need to add some delay when executing the tests just to avoid `flaky` tests.
* Basically in UI tests, We need to ensure one action completes before another action starts.
* when we have used espresso, It already synchronously handled things.
* But sometimes there are other scenarios, Where there is the possibility of `Asynchronous mechanisms` running in the background to be handled, In such cases `resource idling` comes into play.

## `Common use-cases of resource idling`
* Loading the data from the server or a local storage.
* Establishing the connections with the database and handling the callbacks.
* Performing complex logic, and bitmap operations that consume time.