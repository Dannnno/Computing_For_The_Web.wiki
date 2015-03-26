Before proceeding on with this section, make sure you have `pip` installed and you understand how to run Python files from the command line.

## Flask
In order to display our web pages we need to install a 3rd-party library called [Flask][1].  To do that we use `pip` - just enter

    $ pip install flask

and wait for it to finish.  Once flask has been installed, just open up Python and make sure it is working by typing

    >>> import flask

If you don't get any errors from that, everything is working and you can exit the interpreter.  Don't worry about what `import` means - we'll be talking about that soon.

## Hello, World!
The typical starting program for any programming language is a "Hello World" application, so I see no reason to diverge.  Type the following into a file called "firstwebpage.py".  Don't worry if you don't understand it all - I'll explain it to you in a moment.

    import flask

    app = flask.Flask(__name__)

    @app.route('/')
    def index():
        return "Hello, World!"

    app.run()

Then from the command line navigate to the correct directory (go check the last lesson if you need any tips) and enter

    $ python firstwebpage.py

You should see something like

    $ python firstwebpage.py
     * Running on http://127.0.0.1:5000/

This means that your webpage is being served from the IP address `127.0.0.1` on the port `5000`, which is code for your computer's `localhost`.  Open up your web browser and type in "localhost:5000" and you should see a blank white screen with the words "Hello, World!" displayed.  Congratulations! You've served your first webpage!

## What just happened?
Lets break that code down line by line.  The first line uses an `import` statement to include the `flask` library in your program - without it we wouldn't be able to use anything `flask` makes.

The next line creates a variable called `app` that stores the result of `flask.Flask(__name__)`.  You don't need to understand how that works - all it does is give you something that you can turn into a webpage.  The period essentially means `of` and works right to left.  For example, `a.b.c` would mean "`c` of `b` of `a`".

After that we make a function, with a twist.  The line `@app.route('/')` is called a decorator, but don't worry about that.  All you need to know is that this line is what lets you make a specific webpage.  The argument in the parentheses `'/'` is the URL of the page that should be displayed by this function - so, if we wanted to make a webpage at `localhost:5000/me` we would put `'/me'` there instead.  

Then, we define a function as normal - in this case we call it `index`.  Lastly, the return value of this function is what will be displayed to the webpage.  We'll go over more sophisticated versions later.

Finally, we run our webpage through the `app.run()` line.  All this does is tell Python that we can start serving the webpage.  

## Strings
What are all of these things in quotation marks?  They are another data type called strings.  You've already seen integers (`1`) and floating point numbers (`1.0`), and now you've seen strings (`'Hello'` or `"Hello"`).  Strings are the literal characters that should be displayed, and _must_ be enclosed in either single or double quotation marks.

## Homework
Try and make a few more webpages.  Make one for:

  - '/me' that describes yourself
  - '/email' that has your email address
  - and something else of your own choosing

Play around with the things you've learned in this section until you get comfortable with them.  Next we get to learn how to make more interesting web pages using HTML.

  [1]: http://flask.pocoo.org/