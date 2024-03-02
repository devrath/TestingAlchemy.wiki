## `Difference between Mock & Spy`
| **Mock Objects** | **Spy Objects** |
|-------------------|------------------|
| **Purpose**       | Mock objects are designed to replace real objects in a test scenario. They are used to verify interactions and behavior between the code being tested and the dependencies. | Spy objects, on the other hand, are real objects that have been instrumented to record information about their interactions. They allow you to monitor the behavior of a real object without completely replacing it. |
| **Behavior**      | Mocks are set up with specific expectations regarding the methods or functions that will be called during the test. They record these expectations and, after the test is run, verify that the expected interactions occurred. | Spies observe the methods or functions of the actual object and record information such as the number of times a method was called, the arguments passed, or even the return values. Unlike mocks, spies don't typically have pre-set expectations; they passively observe the behavior. |
| **Verification**  | The main focus of mocks is on interaction verification. You check whether the expected methods were called with the correct arguments and in the expected order. | Verification with spies is more about checking the state or the history of interactions after the fact. You inspect the recorded information to ensure that the code being tested behaved as expected. |




