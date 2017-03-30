The DOM (Document Object Model) is the standardized API provided by browsers to JavaScript code that runs in the browser, such as when loaded from a web page.

## MDN Reference

**General**

> [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/) |
[Introduction](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction) |
[Whitespace](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Whitespace_in_the_DOM) |
[Event Reference](https://developer.mozilla.org/en-US/docs/Web/Events)

**Interfaces**

> [CharacterData](https://developer.mozilla.org/en-US/docs/Web/API/CharacterData) |
[Document](https://developer.mozilla.org/en-US/docs/Web/API/Document) |
[Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) |
[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event) |
[EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget) |
[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) |
[Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) |
[NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) |
[Window](https://developer.mozilla.org/en-US/docs/Web/API/Window)

## The Host Object

JavaScript has a concept called the _host object_ (or _global object_), which is an object provided by the host environment, rather than built-in to the language.  This object's properties are in-scope for all code.

In the browser, the host object is the window object.  When you access the built-in `alert()` method or `localStorage` property, you are actually accessing properties on the window object.  You can make your code more explicit by saying `window.alert()` (`window` is a property on the window object that points back to it), but it's usually not necessary.

> The fact that JavaScript is designed to live in an a host environment that provides a host object is one of the reasons it is so common to see it embedded into all kinds of servers and applications.  For example, JavaScript is frequently the shell for NoSQL data stores, with the database providing a host object to enable interacting with it.
>
> Node.js has a different host object than browsers because Node.js doesn't have a window, and has different needs.

## Core Concepts

**The HTML Document**

The DOM provides a representation of the HTML document _(`Document`)_ as a tree of nodes _(`Node`)_ possessing various properties and methods.  HTML elements _(`Element` + `HTMLElement`)_, text _(`CharacterData`)_, and comments _(`Comment`)_ are all nodes in the tree.  Even the attributes _(`Attr`)_ on HTML elements (like `id` and `class`) are nodes, though you rarely use them as such.

**Whitespace**

All whitespace in the text content of the original document is represented in the DOM (not including whitespace within tags).

* There will be some text nodes that contain only whitespace.
* Some text nodes will have whitespace at the beginning or end.

**Events**

Nodes can also have event handlers _(`EventTarget`)_ attached to them, and once an event _(`Event`)_ is triggered, the event handlers get executed.  Events that aren't handled by that element "bubble up", triggering the event handlers of parent elements recursively until the event is handled (or discarded if not).

**Base URL**

The base URL is used to resolve relative URLs, and is the URL up to the last `/`.  If your location is `http://example.com/foo/bar.html`, the base URL is `http://example.com/foo/`, and a link to `style.css` will resolve to `http://example.com/foo/style.css`.

**Selector Strings**

There are several DOM methods that take a _selector string_ to return a list of HTML elements (ex: `getElementsByClass()`).  Selector strings contain one or more comma-separated CSS selectors, and will return any element that matches any selector.

Examples:

* `p.warning, p.note` -> _returns all p elements whose class is either 'warning' or 'note'_
* `#main, #basic, #exclamation` -> _returns first element whose ID is one of 'main', 'basic', or 'exclamation'_



