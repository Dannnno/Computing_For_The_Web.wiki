Make sure you're comfortable with variables and functions in Python before continuing onto this section.

## Decisions, decisions
As I'm sure some of you realized, you aren't always going to want to do the same thing.  For example, lets say you need a program that determines if the temperature is good for swimming.  Lets say that there are three cases.

```
Temperature <= 75 degrees (Fahrenheit) -> Too cold!
Temperature >= 105 (Fahrenheit) -> Too hot!
Otherwise -> Just right!
```

We want to write a Python program that will tell us if we should go swimming based on the current temperature.  Make a new file called "goswimming.py" and write a function

```python
def goSwimming(temp):
    ...
```

And what now?  We haven't learned how to do something differently based on the conditions at hand!  Introducing...

## The `if` statement
Python provides us a handy tool called the `if` statement.  It works like this

```python
if condition_a:
    do_something()
else:
    do_something_else()
```

Cool!  We can use that in our function

```python
def goSwimming(temp):
    if temp <= 75:
        print "Too cold!"
    else:
        print "Just right!"
```

That still isn't quite right though... We don't want to leave the air conditioning if its too hot outside.  So we use a nested `if` statement.

```python
def goSwimming(temp):
    if temp <= 75:
        print "Too cold!"
    else:
        if temp >= 105:
            print "Too hot!"
        else:
            print "Just right!"
```

That's a little wordy though, so we use an `elif` instead.

```python
def goSwimming(temp):
    if temp <= 75:
        print "Too cold!"
    elif temp >= 105:
        print "Too hot!"
    else:
        print "Just right!"
```

And now we can handle any of these situations.

## Truthy vs not truthy
Python lets us interpret anything as being "True" or not.  Lets go through some examples

```python
True
False
```

These are booleans - they mean truth and falsehood.

```python
1, -1, 1234123, 2134.12349, etc
0
```

Numbers can be 'truthy' too!  Any non-zero number is considered `True` by Python.

```python
"Hi", "I'm a truthy string", 'So am I!', " "
""
```

The empty string (denoted as `""` or `''`) is considered 'non-truthy', while all other strings are 'truthy'.  Make sure you note that an empty string is not the same as a string with only whitespace - `"     "` is a string of spaces and is truthy!

There are a lot more data types in Python, and each of them is handled differently.  We'll talk about them as they come up, or you can try them out yourself!

Congratulations, you've written your first conditional statements in Python.  Next we'll talk about HTML templates so we can use these conditionals in our Flask application.