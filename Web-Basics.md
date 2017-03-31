**The Web**

The web is a collection of resources fetchable over the internet using the HTTP/HTTPS network protocols.
A web resources is identified by a URL, which is the resources's address.
Example: https://www.google.com/

**URLs and Resources**

Most URLs you come across point to HTML documents (aka "web pages"), but every resource has its own URL, like this icon image: https://www.google.com/favicon.ico

**Web Browsers**

You usually load and view web resources using a web browser, such as [Firefox](https://www.mozilla.org/en-US/firefox/new/), [Google Chrome](https://www.google.com/chrome/browser/desktop/), or [Microsoft Edge](https://www.microsoft.com/en-us/windows/microsoft-edge).

**Web Servers**

When your enter a URL in your browser (or click a link), your browser connects to a web server somewhere on the internet and requests the resource for that URL, which the web server then responds with (if it is found and you are authorized to access it).
Your browser than displays the contents of the resource in the content area of its window.

## URLs

It is important to understand the different parts of a URL.
Let's use `http://www.example.com:80/help/search.html?query=monkey&results=10` as our example.

    http://  www.example.com  :80  /help/search.html  ?query=monkey&results=10
    -------  ---------------  ---  -----------------  ------------------------
    protocol     domain       port       path               querystring

* **Protocol** — Which protocol to use to fetch the resource.  This is usually `http` or `https`, but if you drag a file from your computer onto your browser window, the resulting URL will use the `file://` protocol.  Most browsers will default to 'http' if you don't specify.

* **Domain** — The domain name is used to find the web server's location on the internet.  Specifically, the browser (or operating system) will send a request to a domain name server to get the IP address for that domain, then attempt to connect to the web server at that address.

* **Port** — When connecting to another computer on the internet, you have to specify which port on that computer you want to connect to.  (Most computers have 65,536 possible port numbers, from 0 to 65,535.)  The default port is 80 for HTTP and 443 for HTTPS.  If a URL doesn't specify the port, the default is assumed.

* **Path** — This specifies the location of the web resource on the web server.  The default is `/` if you don't specify, so if you enter `www.google.com` in your browser, it will contact the web server at www.google.com and request the `/` path (aka "root path").  If the path ends with a `/`, the web server will usually look for a file in that directory called index.html and return that.  (If no index exists, some web servers will instead return a directory listing for that director.)

* **Querystring** — This optional part lets you provide arbitrary parameters (name/value pairs) to the web server in order to perform a task or customize the resource being fetched.  Querystring parameters are often used to submit the results of a form, such as when searching google for monkeys: https://www.google.com/?q=monkeys

## HTTP

HTTP standards for HyperText Transfer Protocol, and is a text-based client/server network protocol, usually spoken over a TCP connection.
It uses a simple request/response loop to let web clients (usually browsers) fetch web resources (usually HTML documents) from web servers.

**Request Messages**

After establishing the connection, the browser will use HTTP to request a web resource by sending a _request message_.
It will look something like this:

```
GET /docs/index.html HTTP/1.1
Host: www.example.com
Accept: image/gif, image/jpeg, */*
Accept-Language: en-us
Accept-Encoding: gzip, deflate
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)
(blank line)
```

**The Request Line**

The first line, called the _request line_ or _start line_, has three parts:

* HTTP Method or Verb — In this case, the method is `GET`, which simple retrieves a resource.  HTTP has a small set of methods that include `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, and a few more obscure ones.
* Request Target — This is the path component of the URL.
* HTTP Version — Originally `HTTP/1.0`, later updated to `HTTP/1.1`.  (HTTP/2 is out now, but is an advanced topic.)

> In HTTP/1.0, the connection was closed after one request/response.
> HTTP/1.1 allows the web server to choose to keep the connection open for a short time so the client can send multiple requests without the overhead of establishing a new connection each time.

**Request Headers**

After the first line comes a series of optional headers which can provide more information about either the request or the client doing the requesting.
Each header consists of a name, a colon (:), and a value, and is terminated by a newline character.

For example, the `Accept-Language` header informs the web server what languages the client (or user) is willing and able to consume.

(See: [Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers))

**The Host Header**

The `Host` header is of special importance.
When you tell the browser to request a web resource, it converts the domain name to an IP address, then connects to that IP address.
However, multiple domains can point to the same IP address, and since the request line only specifies that path (not the domain), the web server might not know which web site you're trying to reach.

The host header was introduced (and made required) in HTTP/1.1 to solve this problem.
The value is simply the domain and (optionally) the port.
Example: `www.google.com` or `www.google.com:80`

**Response Messages**

The web server will respond (also using HTTP) with a _response message_ with may or may not include either the requested resource or an error message.

If the request is successful, the response will look something like this:

```
HTTP/1.1 200 OK
Date: Sun, 18 Oct 2009 08:56:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Sat, 20 Nov 2004 07:16:26 GMT
ETag: "10000000565a5-2c-3e94b66c2e680"
Accept-Ranges: bytes
Content-Length: 44
Connection: close
Content-Type: text/html
X-Pad: avoid browser bug
(empty line)  
<html><body><h1>It works!</h1></body></html>
```

**Status Line**

The first line, called the _status line_, has three parts:

* HTTP Version
* Status Code — A three-digit number indicating a particular success or failure condition.  The most common are 200 (successful GET) and 404 (resource not found error)  (See: [Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status))
* Status Text — A text label for the status code that's easier to understand if you don't have the codes memorized.  (200 -> `OK`, 404 -> `Not Found`, etc)

**Response Headers**

Like request headers.
(They even share many of the same header names for the same purpose.)

**Response Body**

The last part of the response message (after the empty line) will contain either the requested resource or a longer error message / document.

Both are optional.
For example, when you make an HTTP request using the `HEAD` method, it only returns headers with no body.


---
To do: localhost, HTML, CSS, JavaScript, DOM