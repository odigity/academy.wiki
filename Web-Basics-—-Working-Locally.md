There are two ways to use your browser to view HTML documents on your computer while working on them:
* open as a file
* run a web server locally _(recommended)_

The differences are subtle, and will be covered below.

## Run a Web Server

The best way to work is to run a web server on your desktop and access the the site from your browser using an HTTP URL.
That most closely simulates real-world conditions, with a web browser connecting to a web server and speaking HTTP.
(The browser behaves slightly differently when you simply open a file directly.  See [Open as a File](#open-as-a-file) for details.)

**serve (NPM package)**

Since you should have [Node.js](https://nodejs.org/en/download/) installed on your desktop for dev purposes anyway, the easiest way to run a web server is install the [serve](https://www.npmjs.com/package/serve) NPM package:

    Windows
    > npm install -g serve
    Linux, Mac OSX
    $ sudo npm install -g serve

This will install the `serve` command, which you can run in any directory to serve the files in that directory:

    $ serve
    Running on http://localhost:3000

The output will conveniently show you the URL you can use to reach the web server.
The root path (`/`) will load the index.html file in the directory you ran the `serve` command, or if none exists, will show a directory listing.

The command will "bind" to port 3000 by default, which is a common convention when developing locally.
You can change that with the `-p` parameter:

    $ serve -p 5000
    Running on http://localhost:5000

**localhost**

The localhost domain is a special domain that browsers and operating systems recognize as meaning "this computer".

Technically, it translates to the IP address 127.0.0.1, which is a special IP address that means "this computer".
You could use the IP address directly (http://127.0.0.1/), but some things work differently with IP address URLs, such as cookies which are tied to the domain.
Best to just use localhost.

## Open as a File

Alternatively, you can view a file in your browser by opening it directly, either by using File -> Open File and navigating to the file on your computer, or simply dragging the file onto the browser window.
Either one will result in a URL that uses the `file://` protocol instead of `http://`, which will look something like this:

    Chrome:   file:///C:/Users/Jon/Documents/Home%20Schooling/Mosaic/Grid%20Game/index.html
    Firefox:  file:///C:/Users/Jon/Documents/Home%20Schooling/Mosaic/Grid%20Game/index.html
    IE:       C:\Users\Jon\Documents\Home Schooling\Mosaic\Grid Game\index.html  (HORRIBLE!)



