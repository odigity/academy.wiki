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

## The Window Object

Since the [window](https://developer.mozilla.org/en-US/docs/Web/API/Window) object is the global object, you don't need to use `window.` to access its properties and methods, though sometimes it helps to make the situation more clear to others reading your code.

**Useful Properties**

* `console` — the [Console](https://developer.mozilla.org/en-US/docs/Web/API/Console) object, which you will frequently use to write messages to the console while debugging your code (`console.log(msg)`)
* `document` — the [Document](https://developer.mozilla.org/en-US/docs/Web/API/document) object
* `history` — the [History](https://developer.mozilla.org/en-US/docs/Web/API/History) object
* `innerHeight` — the height (in pixels) of the viewport, including the horizontal scrollbar (if rendered)
* `innerWidth` — the width (in pixels) of the viewport, including the vertical scrollbar (if rendered)
* `localStorage` — the [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) API
* `location` — the [Location](https://developer.mozilla.org/en-US/docs/Web/API/Location) object, which you can use to get/set the current location (the URL in the location bar)
* `scrollX` — the number of pixels that the document has already been scrolled horizontally
* `scrollY` — the number of pixels that the document has already been scrolled vertically

**Useful Methods**

* `alert( msg )` — pops open a dialog box with the specified message
* `close()` — closes window (only works on windows opened by a script in the first place)
* `confirm( msg )` — like alert(), but with OK and Cancel buttons; returns boolean result
* `open( url, name, options )` — creates and returns new window object; see [open() docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/open) for details
* `prompt( msg, default )` — like alert(), but prompts user for input, which is returned
* `scrollBy( x, y )` — scroll document by given amount
* `scrollTo( x, y )` — scroll document until coordinates are in top-left corner

## The Document Object

The [document](https://developer.mozilla.org/en-US/docs/Web/API/Document) object is the root node in the DOM tree, and is accessible via the `document` property on the window object.

**Useful Properties**

* `activeElement` — the currently focused element (or body/null of no element focused)
* `body` — the &lt;body&gt; or &lt;frameset&gt; element
* `documentElement` — the document's first child [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) (normally the &lt;html&gt; element)
* `forms` — list of all &lt;form&gt; elements (list -> [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection) object)
* `head` — the &lt;head&gt; element
* `images` — an list of all images (list -> [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection) object)
* `lastModified` — the timestamp (string) on which the document was last modified
* `links` — list of all hyperlinks (list -> [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) object)
* `referrer` — the referring URI
* `title` — sets/gets document title

**Useful Methods**

* `createAttribute( name )` — creates and returns [Attr](https://developer.mozilla.org/en-US/docs/Web/API/Attr) node
* `createComment( content )` — creates and returns [Comment](https://developer.mozilla.org/en-US/docs/Web/API/Comment) node
* `createElement( tag )` — creates and returns appropriate [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) node ([HTMLUnknownElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLUnknownElement) if tag not recognized)
* `createEvent( type )` — creates and returns [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event) object (see docs for types)
* `createTextNode( content )` — creates and returns [CharacterData](https://developer.mozilla.org/en-US/docs/Web/API/CharacterData) node
* `elementFromPoint(  x, y )` — returns the topmost element at the specified coordinates
* `hasFocus()` — returns true if the focus is currently located anywhere inside the document
* `getElementById( id )` — returns specified [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), or null
* `getElementsByClassName( names )` — returns [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection) of elements with given class names (whitespace-separated)
* `getElementsByName( name )` — returns live [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) of matching elements
* `getElementsByTagName( name )` — returns live [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection) of elements with given tag name (or '*' for all)
* `normalizeDocument( ? )` — replaces entities, normalizes text nodes, etc.
* `querySelector( selector )` — returns first matching [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)
* `querySelectorAll( selector )` — returns non-live [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) all matching [HTMLElements](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)

## Nodes

## HTML Elements

## Collections

**HTMLCollection**

**NodeList**

## Events

