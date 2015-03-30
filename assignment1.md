## Assignment 1: Variables, functions, modules oh my!

### Question 0: The command line
In the lesson you got a brief introduction to the command line - how to run 
Python and how to navigate directories.  We're going to go into a little more 
depth with those and teach you about a few other things.

#### Python command line arguments
You can run a number of commands with Python from the command line, beyond just 
starting the interactive REPL or running a file.  A full list of the commands is 
available [here][1].  For now we're going to just introduce two - the `-i` and 
`-Q <arg>` flags.

The `-i` flag allows you to run a Python file as normal, but load it into the 
Python interpreter.  This lets you run the code (and load any functions you 
might have written) and then type in more commands that use that code.  

The `-Q <arg>` flag lets you specify the division behavior.  If `<arg>` is `old` 
then the normal 2.7 behavior is used.  If `<arg>` is `new` then the 3.x behavior 
is used - i.e. `3/4` would be equal to `0.75` instead of `0`.  If `<arg>` is 
`warn` then Python will warn you when you try to do integer division (while 
still using the old behavior) and if `<arg>` is `warnall` then Python will warn 
you whenever you try to divide (while still using the old behavior).

##### Problem 0.1
Write a Python function to convert from Fahrenheit to Celsius in a file.  Then 
run this file using the `-i` flag and test your code from the interactive 
interpreter.  You shouldn't write any `print` statements or call your function 
inside of your file.

##### Problem 0.2
Write a Python function that makes use of division, and will behave differently 
depending on the argument given to the `-Q` flag.  Run the file using all of the 
different `-Q` flags to see what happens.

##### Problem 0.3 - Navigating directories
You've seen how to use `cd` and `ls`/`dir` to navigate directories from the 
command line.  Read more about them.  On OSX or Linux you can use `man` to learn 
more about them - just type `man <commandname>` into the command line and it 
will tell you all about them.  On Windows you're going to have to experiment 
with them, or do some Google searches.

#### Redirecting output to a file
Sometimes it isn't convenient to output everything to the command line - 
especially if you want to save the result in a file or something.  Its easy to 
do this from the command line.  If you want to redirect output to a file, do 

`$python file_name.py > output_file_name`

And if you want to redirect error messages to a file, do 

`$python file_name.py 2> output_file_name`

If you want to do both, do

`$python file_name.py > output_file 2> error_file`

##### Problem 0.4
Write a Python file that has valid output as well as error messages.  Play 
around with redirecting output.

### Question 1: Naming conventions
Every group has their own conventions for "good" behavior - Python programmers 
are no different.  Python uses a system of "PEP"s (Python Enhancement Proposal) 
to specify aspects of the language.  Two of the most important are [PEP8][2] and 
[PEP257][3].  These specify conventions about indentation, naming, line length, 
etc.  You don't need to read all of it, but I recommend you give it a skim and 
come back to it later.  The most important conventions revolve around naming and 
documentation.  

#### Naming
Naming your variables well is important.  Consider the following code

```python
def f(x):
    a = 9.0/5.0
    b = 32
    c = a * x + b
    return c
```

What does that code do?  What is it for?  You might be able to guess, but it 
would be pretty hard to know that was the purpose.  This is the same code, 
rewritten

```python
def celsius_to_fahrenheit(c_temp):
    scaling_factor = 9.0/5.0
    increment_factor = 32
    f_temp = scaling_factor * c_temp + increment_factor
    return f_temp
```

Isn't that much more descriptive?  You can tell what the code is trying to do 
without thinking twice, and evaluating for correctness is that much easier.  
All names should clearly describe what they do (functions) or what they hold 
(variables).  Ideally this should be done without making your names too long - 
a decent rule of thumb is around 10-15 characters at most for a name.  

By convention, function and variable names should be all lowercase, and with 
underscores (`_`) in place of spaces.  You may see other conventions, such as 
CamelCase (`CelsiusToFahrenheit` or `celsiusToFahrenheit`) but Python 
programmers don't typically use those for functions and variables.  

Files should also be named like this, except with shorter (one word) names 
whenever possible.

### Comments and documentation
Sometimes, however, good names just aren't enough to really understand what 
something is doing, how it is doing it, and why.  This is why good comments and 
documentation is important.  You can write comments in Python like this

```python
# Converts from celsius to fahrenheit
def c_to_f(c):
    # The formula for celsius to fahrenheit
    return 9.0/5 * c + 32
```

The lines starting with a `#` (I'll call it a pound sign, but you can call it 
whatever you want) are comments - they are ignored by the Python interpreter.  
Comments should be used to explain how code works.

If you want to explain what something does, or why it exists, you should use a 
docstring instead.  Docstrings look like this

```python 
def c_to_f(c):
    """Calculates a Fahrenheit temperature based on a given temperature
       in Celsius.

       Parameters
       ----------
       c : number
           The temperature in Celsius.

       Returns
       -------
       number
           The temperature in Fahrenheit.

       Examples
       --------
       >>> c_to_f(100)
       212.0
       >>> c_to_f(-40)
       -40.0
    """

    return 9.0/5 * c + 32
```

A docstring is a string (we'll talk about those soon) that follows directly 
after the function definition, before any other code.  It should explain what 
the function does, what parameters it takes, and what it returns.  There are 
many different styles of docstrings.  My personal favorite is the [numpydoc][4] 
style, and is what I will use for all of my code samples.  I strongly encourage 
you to write your docstrings before you write the body of your function - this 
is because you should already know what your function will do and why, as well 
as details such as return type and parameters.  You might be saying that the 
docstring is way longer than the code - that's okay.  Well documented code is a 
boon to everyone who reads it, and you'll read much more code than you write.

#### Problem 1.0
Install three tools - [`flake8`][5], [`flake8-import-order`][6] and 
[`pep257`][7].  You can install them by running the commands

```bash
$ pip install flake8
$ pip install flake8-import-order
$ pip install pep257
```

These are tools people have written to check that your code abides by the 
standards for PEP8 and PEP257.  You can use them as follows

`$ flake8 <your_file_name>`
`$ python -m pep257 <your_file_name>`

And they will tell you what (if any) violations of those PEPs there are.  
Write some code to do anything you want, and check them with these tools.  
Fix your code until no more errors are found.

### Question 2: Variables  
Something you should have started to pick up on is that variables store values,
and these values have *types*.  The type of a value is just a description of 
what kind of data the value represents, and how the computer should interpret
that value.  We've already seen a few different types of values - integers like
`1`, floats like `1.0`, and strings like `"1"`.  In some languages you have to 
declare the type of a variable, and you can't ever change it.  This is called 
"static typing", and Java is a classic example of it.  For example, to store the
three values I just mentioned you would need to do something like

```java
String s = "1";
int i = 1;
float f = 1.0;
```

Python on the other hand has "dynamic types" (and more advanced, "duck typing").
This lets us do the same thing this way instead:

```python
s = "1"
i = 1
f = 1.0
```

There are advantages and disadvantages to both of these strategies, most of 
which are beyond the scope of our discussion.  One important aspect of dynamic
typing is that we can change the type of the variable at will.

```python
s = "1"
print(s, type(s))
s = 1
print(s, type(s))
s = 1.0
print(s, type(s))
```

This is perfectly valid Python code (the `type` function just tells us what the
type of the variable is).  We couldn't do the same thing in a staticly typed
language.

Lastly, we need to understand the order in which things happen.  For every 
occurence of `x` in the following code, try to figure out what the current value
of `x` is.

```python
x = 1
x = x + 1
```

Stuck?  Lets try renaming these variables, and see if you can do it then

```python
x0 = 1
x1 = x0 + 1
```

Is that easier?  Lets take it line by line.  The line `x = 1` creates a variable
name `x` and binds it to a value of `1`.  The next line also creates a variable 
name `x` and binds it to a value of `x + 1`.  It does this by first evaluating
the right hand side for the current value of `x`, which is `1`.  It resolves 
`x + 1` as `2`, and then binds the name `x` to a value of `2`.  This can be more
simply written as

```python
x = 1
x += 1
```

which functions in exactly the same manner. 

#### Problem 2.0
Write a program that uses the same variable name over and over again, and with 
different types.  Try to identify some problems with this method.

### Question 3: Scope
scope inside and outside of functions
imports
scope between modules

### Question 4: Void functions

### Question 5: Fruitful functions

### Question 6: Recursion

probably something simple like factorial

  [1]: https://docs.python.org/2/using/cmdline.html
  [2]: https://www.python.org/dev/peps/pep-0008/
  [3]: https://www.python.org/dev/peps/pep-0257/
  [4]: https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt
  [5]: https://pypi.python.org/pypi/flake8
  [6]: https://github.com/public/flake8-import-order
  [7]: https://github.com/GreenSteam/pep257