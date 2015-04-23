Make sure you're comfortable with JavaScript, HTML, and CSS before you start on this.

## jQuery
jQuery is a JavaScript library that extends many common client side tasks.  jQuery is so useful that one of the top "answers" to JavaScript questions on Stack Overflow is "Use jQuery".  As we'll see, jQuery gives us an easy way to access various elements of an HTML document and manipulate them accordingly.  This will be a very basic introduction to jQuery.

## Getting jQuery
In order to have access to the jQuery library in your scripts you'll need to link to the jQuery library.  Setup a Flask directory, and make this your HTML file.

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Learning jQuery</title>
        <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
        <!-- We get jQuery from the CDN (Content Delivery Network)-->
    </head>
    <body>
        <h1>Change color using jQuery</h1>
    </body>
</html>
```

This will link to a stable version of jQuery.  For our purposes this version will be sufficient.

## Using jQuery
jQuery has a different method of doing things than pure JavaScript.  Consider the following example (assuming you have your flask directory set up properly).

changeColor.html
```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>Learning jQuery</title>
        <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
        <!-- We get jQuery from the CDN (Content Delivery Network)-->
        <script type='text/javascript' src="{{ url_for('static', filename='changeColor1.js') }}"></script>
        <script type='text/javascript' src="{{ url_for('static', filename='changeColor2.js') }}"></script>
        <link type="text/css" rel="stylesheet" href="{{ url_for('static', filename='changeColor.css') }}"> </link>
    </head>
    <body>
        <h1 id='color'>Change color using jQuery</h1>
        <div id='button1'>Click for JavaScript</div>
        <div id='button2'>Click for jQuery</div>
    </body>
</html>
```

changeColor1.js
```javascript
window.onload = function() {
    var button = document.getElementById('button1');
    var header = document.getElementById('color');
    button.onclick = function() {
        header.style.color = "green";
    }       
}
```

changeColor2.js
```javascript
$('document').ready(function() {
    $('#button2').click(function () {
        $('#color').css("color", "red");
    });
});
```

changeColor.css
```css
#button1 {
    height: 100px;
    width: 100px;
    background-color: green;
}

#button2 {
    height: 100px;
    width: 100px;
    background-color: red;
}
```

Clicking either of those divs will give similar results, but in very different fashions.  Most people strongly prefer jQuery for DOM manipulations because the syntax is much more readable.