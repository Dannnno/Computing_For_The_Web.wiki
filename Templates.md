Make sure you're comfortable with what we've learned about HTML and Flask, as well as if statements, before continuing on.

## Dynamic content
I hope you've been thinking about webpages for a while, and realized that not everything adds up.  Think about a website like Facebook - there isn't anyone manually typing up all of the HTML for your News Feed every time you hit refresh (although that would be pretty cool...).  Instead they (probably - I'm guessing here) use what are called templates.  Templates allow you to generate HTML pages based on some generic layout (template) and fill it with the relevant data.  Flask uses a handy library called [`jinja2`][1] to handle its templates.  You don't need to worry too much about that though, so lets talk about how they work.  Remember our old webpage "first_html.html"?  Make a new folder called "first_template" and set it up like we did for the last Flask exercise.  It should look like this.

```
first_template\
    templates\
        first_template.html
    static\
    first_template.py
```

Once you've done that start with your "first_template.html" file.  For starters, we'll make it look like this:

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>First template</title>
    </head>

    <body>
    </body>
</html>
```

Now make your "first_template.py" file.  It should look like this:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template("first_template.html")

app.run()
```

And run it.  You should just see a blank webpage when you navigate to `localhost`.  Pretty straightforward, right?  Now watch me blow your mind.  Change the body of your HTML file to

```html
<body>
    <h1>{{ python_variable }}</h1>
</body>
```

and your Python file function to

```python
@app.route('/')
def index():
    return render_template(
        "first_template.html", python_variable="Hello, World!")
```

and run your application again, then load `localhost`.  It should look like our earlier websites!

This happens through the magic of templating.  Look back at your HTML file.  It has the line 

```html
<h1>{{ python_variable }}</h1>
```

that makes all of this work.  How it works is that the `{{` and `}}` are used to mark the beginning and end of some Python variable (appropriately named `python_variable`) that is supplied to the template.  Whatever the value of that variable is, it will be displayed in your HTML file.  Now look back at your Python file.  We've changed the line where you call `render_template`:

```python
render_template("first_template.html", python_variable="Hello, World!")
```

This is using what is called a keyword argument - we provide a variable name (`python_variable`) and explicitly give it a value (`"Hello, World!"`).  Behind the scenes Flask and Jinja2 do some magic and substitute the value of `python_variable` into the `{{ python_variable }}` section of our HTML file, and then displays the result.  

## Conditionals and templates
I promised that I would show you how to use a conditional statement in your templates, and I'm going to come through on that promise.  Change your HTML file to look like this

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>First template</title>
    </head>

    <body>
        <h1>{{ python_variable }}</h1>
        {% if python_variable %}
            <h2>You just used a conditional statement!</h2>
        {% else %}
            <h2>You're in the else condition!</h2>
        {% endif %}
    </body>
</html>
```

Notice that I've added some sections below the `<h1>`.  These are how you do a conditional in your template - the same general form as in Python but with a little extra markup.  The `{%` and `%}` mark the start and end of your `if`, `else`, and `endif` (it doesn't know when to stop otherwise), and then you fill in the interior just like you would normally.  Try running your Python file again, both with a "truthy" and "non-truthy" value of `python_variable`.

Congratulations, you've made your first template and used a conditional statement within it!  Next we'll talk about collections and mutability.

  [1]: http://jinja.pocoo.org/docs/dev/