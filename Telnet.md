[Telnet](https://en.wikipedia.org/wiki/Telnet) is the oldest (1969) and simplest common method for accessing a remote shell.
In it's traditional use, it establishes a TCP connection to telnet server (default: port 23), usually a program called `telnetd`, which launches an interactive command shell like [[Bash|Shell — Bash]].
The protocol is extremely simply, and basically just passes 7-bit ASCII characters back and forth unmodified.

It is now deprecated in favor of [[SSH]] due to being complete unsecure.

However, telnet is still a useful debugging tool because you can use it to connect to servers with text-mode protocols (like HTTP, SMTP, POP3, FTP, and IRC).
This let's you interactively enter requests and receive responses.

For example, to interact with a web server, just connect to port 80 on it:

    $ telnet example.com 80

Then you can start typing in an [[HTTP|Web Basics — HTTP]] request (`GET / HTTP/1.1...`).
