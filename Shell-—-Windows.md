* [Windows PowerShell](#windows-powershell)
* [Bash/WSL](#bashwsl)
* [CygWin](#cygwin)

## Windows PowerShell

[Windows PowerShell](https://en.wikipedia.org/wiki/PowerShell) has been built-in to Windows since version 7, and consists of a command-line shell and associated scripting language.

* [What is PowerShell & What can you do with it?](http://www.digitalcitizen.life/simple-questions-what-powershell-what-can-you-do-it)
* [Windows PowerShell Owner's Manual](https://technet.microsoft.com/en-us/library/ee221100.aspx)
* [MSDN PowerShell Home Page](https://msdn.microsoft.com/powershell)

## Bash/WSL

Bash/WSL (Windows Subsystem for Linux) is a join effort by Microsoft and Canonical (makers of Ubuntu) to build Linux binary compatibility into the kernel and provide a built-in Bash-compatible shell.

From [Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/about) (MSDN):

> Bash on Windows provides developers with a familiar Bash shell and Linux environment in which you can run most Linux command-line tools, directly on Windows, UNMODIFIED, without needing an entire Linux virtual machine!
> Bash/WSL allows you to:
>
>   - Run common command-line utilities such as grep, sed, awk, etc.
>   - Use the Linux-compatible filesystem & heirarchy and access fixed Windows storage mounted under /mnt/.
>   - Run Bash shell scripts and Linux command-line apps including:
>       - Tools: vim, emacs, tmux
>       - Languages: Javascript/node.js, Ruby, Python, C/C++, C# & F#, Rust, Go, etc.
>       - Services: sshd, MySQL, Apache, lighttpd
>   - Install additional Linux tools using apt.
>   - Invoke Windows applications from within Bash.
>   - Invoke Linux applications from within Windows!
>
> Bash on Windows runs Ubuntu user-mode binaries provided by Canonical. This means the command-line utilities are the same as those that run within a native Ubuntu environment.

From [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) (Wikipedia):

> Windows Subsystem for Linux (WSL) is a compatibility layer for running Linux binary executables (in ELF format) natively on Windows 10. Microsoft and Canonical partnered together to enable an Ubuntu image to be downloaded and extracted to the user's local machine, and for the tools and utilities contained within that image to run natively on top of the WSL.
>
> WSL provides a Linux-compatible kernel interface developed by Microsoft (containing no Linux kernel code), with user-mode binaries from Ubuntu running on top of it – a Bash shell and command language, with native Linux command-line tools (sed, awk, etc.) and programming language interpreters (Ruby, Python, etc.).
>
> Microsoft envisages WSL as "primarily a tool for developers – especially web developers and those who work on or with open source projects."

Learn more:

* [Learn About Bash on Windows Subsystem For Linux](https://blogs.msdn.microsoft.com/commandline/learn-about-bash-on-windows-subsystem-for-linux/) (MSDN)
* [Everything You Can Do With Windows 10’s New Bash Shell](https://www.howtogeek.com/265900/everything-you-can-do-with-windows-10s-new-bash-shell/) (HowToGeek.com)

## CygWin

From [CygWin](https://en.wikipedia.org/wiki/Cygwin) (Wikipedia):

> CygWin is a Unix-like environment and command-line interface for Microsoft Windows. Cygwin provides native integration of Windows-based applications, data, and other system resources with applications, software tools, and data of the Unix-like environment.
>
> Thus it is possible to launch Windows applications from the Cygwin environment, as well as to use Cygwin tools and applications within the Windows operating context.
>
> Cygwin consists of two parts: a dynamic-link library (DLL) as an API compatibility layer in the form of a C standard library providing a substantial part of the POSIX API functionality, and an extensive collection of software tools and applications that provide a Unix-like look and feel.

CygWin is still maintained by employees of Red Hat and other volunteers, but these days, it probably makes more sense to try Bash/WSL or PowerShell, which basically obsolete the benefits of CygWin.

--

Cygwin is a great tool if you want to live entirely in Windows and want to drive/automate Windows tasks with bash scripts. However, Cygwin is unable to run unmodified Linux binaries.

That's where WSL steps in:

The Windows Subsystem for Linux (WSL), is a new layer of the Windows kernel which aims to provide a high degree of compatibility with the Linux kernel ABI. This allows native, unmodified, Linux ELF64 binaries to run on WSL.

This is how WSL can run a genuine Ubuntu user-land distro, and any packages you download from apt-get, or .deb packages from elsewhere, without any changes.

The point of WSL is to enable developers working on Windows to be able to run many of the tools, and to work on many projects, which depend on Linux binaries, features, behaviors, filesystem layout, process model, etc.

While WSL is still early in its implementation, we're working hard to improve the breadth and depth of our syscall implementations to steadily improve WSL's ability to run an ever larger set of tools, and support a rapidly growing number of Ruby, Java, node, etc. packages and projects.

 -- http://askubuntu.com/questions/813848/what-are-the-benefits-of-windows-bash-instead-of-cygwin



