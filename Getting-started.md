## Basic information
z21-drive is a Java library which allows your code to communicate with DCC central station [z21](http://www.z21.eu/) (black or white). It provides all functionality for driving trains. It doesn't support moving switches and signals or programming.

## Basics
### Z21 class
The heart of this library is class Z21 (`z21Drive.Z21`). It represents physical z21 and provides all functionality for sending and receiving data. Since there is just one z21, you can't make Z21 objects yourself, but you have to use static Z21.instance. Example:

`Z21 z21 = Z21.instance;`

After that you can use z21's `sendActionToZ21()` to send actions. You can also register to responses and broadcasts with appropriate methods.

### Structure
Classes representing z21 actions/responses are divided into 3 packages:

* `z21Drive.actions`
* `z21Drive.responses`
* `z21Drive.broadcasts`

Actions are classes that your code sends to z21 in order to achieve something (for example switch on lights).
Responses are basically just responses to sent actions. Broadcasts are a little more complicated. You can receive them anytime because they are there to notify you something has happened (for example some other client changed speed on the loco you are driving). They also represent stuff like short circuits and responses to unknown commands.
If you want your code to receive certain broadcasts or responses, you must register a broadcast/response lsitener. The concept used here is pretty much the same that in Java's Swing, except that here we have responses and broadcasts and in Swing you have events.