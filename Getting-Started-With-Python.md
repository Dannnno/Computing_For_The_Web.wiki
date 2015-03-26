##Python
As you may have noticed, there are a lot of different things that go into building a website.  We're going to start from the bottom, and work our way up - using [Python][1].  Python is one of the most popular languages in the world, and is fast becoming the [language][2] [of choice][3] for first time programmers, and one of the most popular languages [in the world][4].

## Why Python?
  - Its easy to learn, and to use
  - There is a literal ton of documentation on the web, as well as many, many high quality examples available
  - It is a very popular language, meaning if you ever need help (I highly recommend [Stack Overflow][5], although make sure you read their [how to ask page][6]) it is readily available
  - There is a massive standard library; this means that the Python developers have identified a ton of common problems and provided an easy pre-built way to come to a solution
  - There is an even larger selection of fantastic 3rd-party modules

## Cool, so lets get started!
Not so fast - unfortunately, as with everything great in life, there are downsides.  It would be fantastic if there were only one version of Python, but there are two similar (but distinct) branches of Python, and different versions within each of those.  The most common versions of Python are 2.6, 2.7, 3.3, and 3.4.  Each of these builds upon the previous, adding new features and fixing new bugs.  For now, we'll be using version 2.7.9, however I plan on indicating what (if anything) would have to change in order to use one of the 3.x versions.

## Setup
Follow the instructions below carefully, or you may run into issues.  If you are unable to do what is suggested here, please make sure you've done everything exactly as instructed, then scroll down to the section marked `Debugging`.

Go to [this page][7] and download the version of Python appropriate for your operating system.  Run the installer (or unpack the tarball if building from source) and when you're done, open up a command line interface.  On Windows, go to your Start Menu and search for "PowerShell".  On Mac or Linux search for "Terminal".  I'd recommend creating a shortcut to this application - you'll be using it very frequently.  Once you have the command line open, you should see something like

    some/path/somewhere/ $

Don't worry if that isn't exactly what yours looks like - it will vary by operating system.  From now on, I'll indicate things you should type on the command line as

    $ type_something_here

where you would type everything after the `$`.

In order to use Python you'll need to get it started.  To do so, run the `python` command

    $ python

You should see something that looks sort of like this

    $ python
    Python 2.7.9 (default, Dec 10 2014, 12:28:03) [MSC v.1500 64 bit (AMD64)] on win32
    Type "help", "copyright", "credits" or "license" for more information.
    >>>

Again, don't worry if you don't see exactly that - it'll vary by OS.  From here you can type various Python commands and see their result - this is called a REPL (Read Eval Print Loop).  We'll talk about how to use this later.  For now, exit Python by typing in

    >>> exit()

and you should see your normal command line interface again.  Now there should have been one other utility also installed called `pip`.  `pip` is a package manager for Python - it lets you easily download new 3rd-party libraries for use.  Lets make sure that you have it installed by running

    $ pip --version

where you should see some information about your `pip` version.

Congratulations!  You've successfully installed Python and you're ready to get started as a web developer!

#Debugging
Coming soon...



  [1]: https://www.python.org/
  [2]: http://cacm.acm.org/blogs/blog-cacm/176450-python-is-now-the-most-popular-introductory-teaching-language-at-top-us-universities/fulltext
  [3]: http://lifehacker.com/five-best-programming-languages-for-first-time-learners-1494256243/1497409477
  [4]: http://www.itworld.com/article/2694519/more-proof-that-it-s-python-s-world-and-we-re-just-living-in-it.html
  [5]: http://stackoverflow.com/
  [6]: http://stackoverflow.com/help/how-to-ask
  [7]: https://www.python.org/downloads/release/python-279/