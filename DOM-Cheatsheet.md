The DOM (Document Object Model) is the standardized API provided by browsers to JavaScript code that runs in the browser, such as when loaded from a web page.

### The Host Object

JavaScript has a concept called the "host object" (or "global object"), which is an object provided by the host environment, rather than built-in to the language.  This object's properties are in-scope for all code.

In the browser, the host object is the window object.  When you access the built-in `alert()` method or `localStorage` property, you are actually accessing properties on the window object.  You can make your code more explicit by saying `window.alert()` (`window` is a property on the window object that points back to it), but it's usually not necessary.

The fact that JavaScript is designed to live in an a host environment that provides a host object is one of the reasons it is so common to see it embedded into all kinds of servers and applications.  For example, JavaScript is frequently the shell for NoSQL data stores, with the database providing a host object to enable interacting with it.

Node.js has a different host object than browsers because Node.js doesn't have a window, and has different needs.