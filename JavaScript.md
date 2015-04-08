Make sure you're comfortable with what we've learned about CSS and HTML before continuing onto this part.

## JavaScript
JavaScript is a scripting language that is primarily used to power client-side applications through your web browser, although there are many other uses for the language.  For our purposes we'll be looking at JavaScript as a tool for your web browser.  Lets start with syntax.

JavaScript has different syntax than Python.  For example, the `celsius_to_fahrenheit` function we wrote a while back would look like this in JavaScript

```JavaScript
function celsiusToFahrenheit(cTemp) {
	var convFactor = 9/5;
	var incFactor = 32;
	var result = convFactor * cTemp + 32;
	return result;
}
```

Lets walk through the differences one by one.  In Python we declare a function like

```python
def func_name(args):
```

while in JavaScript we would do

```javascript
function funcName(args) {}
```

Then we control scope using curly braces instead of indentation - indentation in JavaScript doesn't matter from a functionality standpoint (only a visual one, which is still important).  If we changed the indentation in our Python file it wouldn't run, but the JavaScript would (just look worse).

Then to declare variables in JavaScript we don't need to actually declare the type (same as Python), but we do need to tell the browser that it is a variable using `var`.

Lastly, JavaScript uses the semicolon (`;`) to indicate we've reached the end of a declaration.  Declarations are statements such as a variable declaration,
a return statement, etc.  This does not include things such as an `if` statement (which controls scope using curly braces).

Lets see how we can run JavaScript.  The easiest way (if your function doesn't interact with a specific webpage) is to use the developer console of your browser - find out how (for Chrome) [here][1].

Once you have the developer console open, just copy and paste your code into it, press enter, and then treat it like the Python REPL.

That isn't very useful though, so lets see how we can use it in a webpage.
Like CSS, there are multiple ways we can include some JavaScript.

### Adding a script

Make a normal flask directory with an HTML file of "myjs.html".  Your HTML file should look like this:

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Learning JavaScript</title>
        <script type="text/javascript">
        function celsiusToFahrenheit(cTemp) {
            var convFactor = 9/5;
            var incFactor = 32;
            var result = convFactor * cTemp + 32;
            return result;
        }
        </script>
    </head>
</html>
```

We've added a `<script>` to our file, and told the browser that the language used is JavaScript.

If you start your server you probably won't see anything, but if you open up your dev console again you'll be able to use the `celsiusToFahrenheit` function, similarly to if you ran "python -I myfile.py" on your computer.  That still isn't very useful though, so lets display something too.  Add the following body to your file

```html
<body>
    <h1>The result of celsiusToFahrenheit(100)</h1>
    <div id="result" />
    <script>
        document.getElementById('result').innerHTML = celsiusToFahrenheit(100);
    </script>
</body>
```

We've created an empty div with an id of `result`, which is how we access a specific tag from our JavaScript.  The `document` keyword refers to the current webpage (document) that is being viewed, and the `getElementById` method lets us access a given HTML element based on its id.  We then access the `innerHTML` (`<sometag> Inner HTML </sometag>`) and then set it equal to the result of our calculation.  The reason we have to put this into a separate `<script>` tag is because `<div id="result">` hasn't been defined yet - if we tried to access that from the first script it would throw an error - specifically, 

```
Uncaught TypeError: Cannot set property 'innerHTML' of null
```

We get this error because at that point in the script, the element with the id of `'result'` doesn't exist, making it `null`.

You can (and should) keep your dev console open when testing your webpages that use JavaScript - that is where important information (such as these errors) would be displayed.  

This still requires us to put everything directly into our HTML file, which for the same reasons as with CSS is not preferred.  Instead we can put it into a JavaScript file and link to it from our HTML file.

Change your HTML to look like this:

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Learning JavaScript</title>
        <script type="text/javascript" src="static/ctof.js" />
    </head>
    <body>
        <h1>The result of celsiusToFahrenheit(100)</h1>
        <div id="result" />
        <script>
            document.getElementById('result').innerHTML = celsiusToFahrenheit(100);
        </script>
    </body>
</html>
```

And move your JavaScript function to the file "ctof.js" in the 'static' folder. One interesting point - its often better to link your JavaScript files at the end of your file.  Thats because if its at the top, the browser will stop displaying elements in order to load the JavaScript, and in general your users will be happier if the webpage finishes displaying everything before it finishes loading all of the JavaScript.

Also note that you can use the `url_for` function to provide the JavaScript file more safely.

You might be asking yourself why we had to learn a brand new programming language just to do that - after all, with templates we could do the same thing in Python!

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Learning JavaScript</title>
    </head>
    <body>
        <h1>The result of celsiusToFahrenheit(100)</h1>
        <div>{{ celsius_to_fahrenheit(100) }}</div>
    </body>
</html>
```

Which is true, but there are tasks that you can't complete without JavaScript - for example, changing a web page's appearance.

### CSS Styling with JavaScript
Lets say we have a box we want to change colors when we click it.  Lets make a new HTML file

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>CSS tricks!</title>
        <style>
            .block {
                position: absolute;
                background-color: green;
                left: 50px;
                width: 90px;
                height: 90px;
                margin: 5px;
            }
        </style>
        <script>
            function changeColor(element) {
                if (element.style.backgroundColor == "green") {
                    element.style.backgroundColor = "red";
                } else if (element.style.backgroundColor == "red") {
                    element.style.backgroundColor = "blue";
                } else {
                    element.style.backgroundColor = "green";
                }
            }
        </script>
    </head>
    <body>
        <div class=block onclick="changeColor(this);" />
    </body>
</html>
```

Lets take a second to parse through this.  In the header we're declaring a styling for things of class `block` and giving it some attributes related to size, position, and color.  Then we have a function called `changeColor` that takes some element as an argument, and then switches its color between green, red, and blue.  Lastly we have a `<div>` of class `block` that executes some JavaScript when it is clicked.  If we serve this webpage you can click the box to see its colors change.  This is something you can't accomplish with Python and templating!

Congratulations, you know enough JavaScript to get started!  Next we're going to talk about jQuery - the tool all the cool kids use.

  [1]: https://developer.chrome.com/devtools/docs/console