The first part of this section doesn't require anything except for a text editor and your web browser.  The second part will require you to understand how to run a flask script and view the resulting web page.

## Web pages
Hopefully you're pretty familiar with web pages - you're viewing one right now!  In general, these web pages you're looking at use something called [HTML][1] (among other things) to display content.  HTML stands for "HyperText Markup Language".  HTML documents use tags and attributes to control the layout and appearance of your web pages.  Lets get started by looking at someone else's HTML.  If you're using a modern internet browser, you should be able to right click (or equivalent for your operating system) on a web page and select an option "View Page Source".  Select that option, and you should see a new document full of things like `<h1>`.  This is the source code for the webpage you're viewing, and `<h1>` is a tag.  Lets ignore that page though - its probably a little more complicated than we're ready for.  Open up your text editor and make a new file called "first_html.html".

## Our first HTML web page
Every HTML file should consist of a four primary components - a `<head>` and a `<body>`, as well as a `<!DOCTYPE>` and an `<html>` tag.  Furthermore, (most) HTML tags should have both an opening and closing tag, i.e. `<head>` and `</head>`.  Type the following into your "first_html.html" file.

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>My First Webpage!</title>
    </head>
    <body>
        <h1>Hello world!</h1>
    </body>
</html>
```

The first line is how you tell the browser what sort of page this is.  The next is how we tell the browser what is inside of this page - everything in between the opening `<html>` tag and the closing `</html>` tag is part of our web page.  Then, we include important "metadata" inside of the `<head>` - this is information about the page itself, but not things that should be displayed to the viewer.  Then we have our `<body>` which contains everything that the user should see - in this case a header (denoted by the `<h1>` tag) with the words "Hello world!".  If you save this file and then open it with your web browser, you should see something like this:

![Hello world!][2]

There are many different tags you can use in HTML, and we're going to learn about some of them as we go through this course.  There are plenty of resources available online however, so feel free to research some of your own!

## Combining this with Flask
So cool, we can make a webpage with HTML.  But what does that matter?  How can I combine that with what we did with Flask?  I'm glad you asked - there are two ways you can do this with Flask.  I'm going to show you the first (bad) way, and then I'll show you the second (better) way.

### The first way
Remember that file we made called "first_webpage.py"?  Make a new file called "second_webpage.py" and type this into the file.

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return """
<!DOCTYPE HTML>
<html>
    <head>
         <title>My First Webpage!</title>
    </head>
    <body>
        <h1>Hello world!</h1>
    </body>
</html>
"""

app.run()
```

Right off the bat you should notice two things here.  The first, is we've changed our import statement.  The second is that we've done something funky in our `index` function.  Lets talk about the import first.

Before, we had the lines

```python
import flask
app = flask.Flask(__name__)
```

This was because we imported `flask`, and then to use things inside of `flask`, such as `Flask` we had to use the `.` operator.  That gets to be a little annoying if you're using a lot of different things from `flask` though, so instead we can tell Python what we want to import from `flask`.  We do that by typing `from flask import Flask` and then we can use the name `Flask` directly.

Next, we have those weird triple quotation marks.  All those mean is that everything up until the next triple quotation marks is a string - including new lines.  If you tried to do this with single quotation marks you would get `SyntaxError`s.  This is an easy way to use a string that takes several lines.

Now if you run this and go to `localhost:5000` you should see the same webpage as before.

## The second way
You might have noticed that this is pretty ugly, and could get out of hand if you had a really long webpage.  This is why we use what are called templates.  Templates are a way to make dynamic HTML - HTML that you don't have to hardcode.  For now we're going to stick with static webpages, but templates are coming soon.  This is pretty important now, so pay attention.  We're going to want to set up a directory to hold everything we need in the correct locations.  Inside of your folder where you're doing all of this, make a new folder called "third_webpage".  It should look like this

```
third_webpage\
    templates\
        first_html.html
    static\
    third_webpage.py
```

Every line that ends with a `\\` is a folder.  Inside of the file "third_webpage.py" write the following.

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template("first_html.html")

app.run()
```

You'll notice that we've added something else to our `import` statement - something called `render_template`.  Python lets us import multiple things from one package, and `render_template` is a super important function that lets us display HTML files.  Then, inside of your function, replace the string of HTML with the line indicated there.  This function will look inside of our `templates` folder and try to find a file called "first_html.html" and then display it.  Copy and paste your previous HTML file into that folder, and then run this script.  You should be able to go to `localhost` and still see the same webpage!

Congratulations!  You've rendered your first HTML webpage with Flask!  Next we're going to talk about conditional statements in Python, and how we can use that to affect our web pages.


  [1]: http://en.wikipedia.org/wiki/HTML5
  [2]: http://i.imgur.com/VdJZNij.png