## `About MockK`
* MockK is a mocking framework used in kotlin for writing unit tests.
* It is used for creating mock objects of real objects.
* We can mock the objects and modify the properties.
* In the mock object, We can Stub the methods and verify the interactions.
* It supports all the features of kotlin.

## `Problems with Mockito that enables us to prefer MockK`
* Mockito cannot `mock` or `spy` final classes 
  * _**Possible Solution**_: 
    * We could make the class open or use interfaces but it requires modifying the code.
    * We could use `mockito-kotlin` wrapper but it requires additional boilerplate code.
    * Mockito doesn't support `private` `static` functions instead we might need to use `power-mock` for this. 
  * _**Alternative**_:`mockK` is a better option for Mockito. 
* MockK is built for kotlin.