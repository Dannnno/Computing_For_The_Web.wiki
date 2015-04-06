Make sure you're comfortable with what we've learned about CSS before you start on this section.

## Identifiers
Lets quickly go over what we've learned in CSS.  We can make a stylesheet file that is linked in our HTML file, and this is what controls the appearance of our webpage (beyond strictly layout).  We can also use a generic rule to cover everything of a certain tag, and we can use a nested rule to get at specific elements within another tag.  But what if we had two `<h2>` tags, but wanted them to have different styling.  The answer?  We use a class or id.

## Classes
Classes are ways we can identify our individual tags.  Consider the following example

```html
<!DOCTYPE HTML>
<html>
	<head>
		<title>Classes</title>
	</head>

	<body>
		<h1 class="first">Stuff</h1>
		<h1 class="second">More stuff</h1>
		<h1 class="first">Stuff again</h1>
	</body>
</html>
```

Here we've used some (rather poorly named) classes to differentiate between our two types of headers (the headers we want to style one way, vs the other).

We can then target these specifically in our CSS file like so

```css
.first {
	color: red;
}

.second {
	color: blue;
	font: Verdana;
}
```

We tell the browser that the tags with a class of `first` (signalled using the `.` symbol) should be styled the first way, and tags with a class of `second` should be styled the other.  We can give the same class name to as many (or as few) tags as we want.  However these class names won't do anything until we've provided CSS instructions for them.

We can also use multiple classes on a single tag.

```html
<body>
	<div class="red" class="verd">Hello there</div>
	<div class="blue" class="arial">Good bye</div>
	<div class="red" class="arial">I'm not leaving yet</div>
</body>
```

```css
.red {
	color: red;
}

.blue {
	color: blue;
}

.verd {
	font: Verdana;
}

.arial {
	font: Arial;
}
```

This would apply each stylistic choice necessary based on the given classes.  We can also specify that we want only things of a certain tag type AND a certain class to be styled.  For example,

```html
<div class="red">Hi</div>
<h2 class="red">Bye</h2>
```
```css
div.red {
	color: red;
	font: Verdana;
}
h2.red {
	color: red;
	font: Arial;
}
.red {
	color: red;
}
```

The browser will select the most specific rule it can to apply to a given element.

What about conflicts?  In general do what you can to avoid them, but read here[1] for more information on how conflicts are automatically resolved.


## IDs
The id of a tag is a lot like its class, but has a few very important distinct attributes.  The first is that an id can be used exactly once per page - so make it count!  You use them a lot like classes.

```html
<h2 id="myheader">hi</h2>
```
```css
#myheader {
	color: purple;
}
```

Here we use the `#` to signify an ID in our CSS file.  You can also use both ids and classes together.

```html
<h2 id="myheader" class="arial">hi</h2>
```
```css
#myheader {
	color: purple;
}
.arial {
	font: Arial;
}
```

IDs can also be used to navigate your webpage.  If you have a webpage at the URL `mypage.com/users` and that HTML file has something with an ID of `posts`, then if you type in the URL `mypage.com/users#posts` your browser will scroll to that section of the webpage. 

## When to use which
For now don't worry too much about this - they do the exact same thing in CSS, but matter a lot more when we get into JavaScript.  For now try to use this to improve your website.

Congratulations, you've learned selectors.  Next we're going to learn about JavaScript.


  [1]: http://css.maxdesign.com.au/selectutorial/advanced_conflict.htm