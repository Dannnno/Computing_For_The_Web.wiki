Make sure you're comfortable with iteration and Flask templates before proceeding.

### Templates
Make a new Flask directory with a Python file named "iteration.py" and an HTML file named "iteration.html".

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('iteration.html')

app.run()
```

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Iteration in Flask</title>
    </head>

    <body>
        <h1>This is how you display all elements of a collection!</h1>
    </body>
</html>
```

You should be able to tell what this should look like (more or less).  Now suppose we want to display the names and phone numbers of your friends.  Lets add that to our Python file, and pass that variable to our template

```python
from flask import Flask, render_template

app = Flask(__name__)

phone_numbers = {'Dan': '123-456-7890',
                 'John': '098-765-4313',
                 'Mary': '783-123-3489'
                 }

@app.route('/')
def index():
    return render_template('iteration.html', numbers=phone_numbers)

app.run()
```

Now how do we take that dictionary and render it with our webpage?

Like this!

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Iteration in Flask</title>
    </head>

    <body>
        <h1>This is how you display all elements of a collection!</h1>
        <table>
            <tr>
                <td>Name</td>
                <td>Number</td>
            </tr>
            {% for name, number in numbers.iteritems() %}
                <tr>
                    <td>{{ name }}</td>
                    <td>{{ number }}</td>
                </tr>
            {% endfor %}                
    </body>
</html>
```

If you run your Python file now you should see all of the names and phone numbers displayed in a nice little table.  The syntax is very similar to that of the for loop in Python - we loop through our dictionary, and display each item.  And just like the conditional templates, we tell Jinja2 when we're done with our loop.

Congratulations!  You've finished the introductory section of Computing for the Web!  You're ready to start tackling real projects.  In the next section we'll start talking about how to make better looking websites!

