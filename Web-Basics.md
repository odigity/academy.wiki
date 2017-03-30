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

* **Domain** — The domain name is used to find the web server's location within the internet.  Specifically, the browser (or operating system) will send a request to a domain name server to get the IP address for that domain, then attempt to connect to the web server at that address.

* **Port** — When connecting to another computer on the internet, you have to specify which port on that computer you want to connect to.  (Most computers have 65,536 possible port numbers, from 0 to 65,535.)  The default port is 80 for HTTP and 443 for HTTPS.  If a URL doesn't specify the port, the default is assumed.

* **Path** — This specifies the location of the web resource on the web server.  The default is `/` if you don't specify, so if you enter `www.google.com` in your browser, it will contact the web server at www.google.com and request the `/` path (aka "root path").

* **Querystring** — This optional part lets you provide arbitrary parameter names and values to the web server in order to perform a task or customize the resource being fetched.  Querystring parameters are often used to submit the results of a form, such as when searching google for monkeys: https://www.google.com/?q=monkeys

## HTTP
index pages
directory listings
URL
 - domain
 - port
localhost
HTML
CSS
JavaScript
DOM