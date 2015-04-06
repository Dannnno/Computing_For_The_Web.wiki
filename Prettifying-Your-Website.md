Make sure you're comfortable with everything we've learned about HTML before continuing onto this section

## Prettier websites
You're probably wondering when we can start making real websites, with real, attractive layouts.  The first thing I should tell you is that it isn't an instant process - I've been doing amateur web development for a while now and I still don't have much of an eye for it.  That being said, I can teach you the skills you need to make fully functional, attractive websites.

## Technologies involved
A lot of things go into makeing websites work.  We've already started talking about one of them, the server.  That usually has very little to do with the actual appearance of the website, which is controlled more by the HTML.  However as we've seen, pure HTML is pretty ugly.  If we want a more aesthetically pleasing site, and a responsive one at that, we need to start learning CSS and JavaScript.  For now we're going to start with CSS.

## CSS
CSS stands for Cascading Style Sheet.  We'll get into what that means, but essentially we provide a style sheet, which is a set of rules for how certain elements of our HTML file should look.  Consider the following simple example.

Make a flask directoy, as usual.  Create a normal python file that will serve a single webpage, "mypage.html".  Then make a file called "mypage.html" in templates/, and "mypage.css" in static/.  Static is where you put files that don't change go - this will generally include all of your css files, as well as any images (or the like) that you want to be available to your website.  Your HTML file should look like this

```html
<!DOCTYPE HTML>
<html>
	<head>
		<title>Learning CSS</title>
	</head>

	<body>
		<h1>I'm a black header</h1>
		<h2>I'm a blue header</h2>
		<h3>I'm a different font header!</h3>
	</body>
</html>
```

Right now we've promised that those three headers will have different appearances.  Now we use CSS to actual enact those changes.  There are three ways to include CSS in your HTML file:
<ol>
	<li>Linking to a stylesheet</li>
	<li>Writting directly in your HTML header</li>
	<li>Inline CSS</li>
</ol>

Those are in descending order of which is more (or less) preferred.  I'm going to start from the bottom, and work my way up.

### Inline CSS
This is when you directly add the CSS to a given tag.  In our example above, it would look like this.

```html
<body>
	<h1>I'm a black header</h1>
	<h2 style="color: blue">I'm a blue header</h2>
	<h3 style="font: Arial">I'm a different font header!</h3>
</body>
```	

Here we use the `style` attribute to add CSS styling to our tags individually.  This is bad because it violates one of the most important programming principles - DRY (Don't Repeat Yourself).  CSS lets us apply styling to multiple things, using a single rule, but we can't do that with our current setup.  For example, if we wanted all our headers to be `<h1>` and to be blue, we would have to say

```html
<!DOCTYPE HTML>
<body>
	<h1 style="color: blue">I'm a black header</h1>
	<h1 style="color: blue">I'm a blue header</h1>
	<h1 style="color: blue">I'm a different font header!</h1>
</body>
```

Which is unnecessary because of...


### The `<style>` tag

We can achieve the same example more intelligently.  Look at this here


```html
<!DOCTYPE HTML>
<html>
	<head>
		<title>Learning CSS</title>
		<style>
			h1 {
				color: blue;
			}
		</style>
	</head>

	<body>
		<h1>I'm a black header</h1>
		<h1>I'm a blue header</h1>
		<h1>I'm a different font header!</h1>
	</body>
</html>
```

The style tag lets us apply a rule to to everything of a certain type.  Here we are applying all of the rules in the `{}` braces to all `<h1>` tags.  However, what if we wanted a consistent theme to all of the pages in our website?  This is why we make separate css files and link them.

### Linking to a stylesheet
Change your HTML file to look like this.

```html
<!DOCTYPE HTML>
<html>
	<head>
		<title>Learning CSS</title>
		<link type='text/css' rel='stylesheet' href='static/mypage.css' />
	</head>

	<body>
		<h1>I'm a black header</h1>
		<h1>I'm a blue header</h1>
		<h1>I'm a different font header!</h1>
	</body>
</html>
```

Here we're linking to a CSS file that exists at 'static/mypage.css'.  Then inside of that stylesheet we can make our styling rules.

```css
h1 {
	color: blue;
}
```

And this will be applied to all of the `<h1>` headers.

Lastly, we can do this more safely with Flask.  In your python file, add the following import

```python
from flask import url_for
```

and then change your `<link>` tag to look like this

```html
<link type='text/css' rel='stylesheet' href='{{ url_for("static", filename="mypage.css") }}'/>
```

This uses the `url_for` function that flask provides, and finds the file within your static folder named 'mypage.css'.

Congrats!  You're ready to start making prettier websites.  Next we're going to talk about how to use classes to group elements of a webpage.