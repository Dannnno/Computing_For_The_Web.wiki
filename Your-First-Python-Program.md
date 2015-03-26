Don't start on this step until you have confirmed that you have a working Python and `pip` installed on your computer, and you understand how to run Python from the command line.

## Variables
Fire up your Python interpreter and get ready to play around with it.  The first thing you can do is math - try it out

    >>> 2 + 2
    4
    >>> 9 * 3
    27
    >>> 2 / 2
    1

You'll also notice some interesting things though.  For example, Python 2.x doesn't handle division very well.

    >>> 3 / 2
    1

This is because `3` and `2` are integers - and Python thinks you want a whole number back, so it "helpfully" truncates them.  To fix this, just make it clear that you care about the decimal places

    >>> 3.0 / 2
    1.5
    >>> 3 / 2.0
    1.5
    >>> 3.0 / 2.0
    1.5

If you use Python 3 you won't have this problem, and I'll show you another way around it in a few lessons.

Now this is all well and good, but what if you wanted to save the result and use it somewhere else?  Easy, you just store the result in a variable

    >>> a = 5 * 5
    >>> a
    25

Here, `a` is a variable storing the result of our calculation, `5 * 5`.  Now anytime we use `a` we can get its value.

    >>> a * 3
    75

We can change the value too!
    
    >>> a = 19
    >>> a * 2
    38

That's pretty handy, and you'll be using variables a lot so take some time to look at this until you understand it.  What if we had some long calculation we wanted to do over and over again?  For example, the formula to convert from Celsius to Fahrenheit is 

    F = (9/5) * C + 32

While we could do this all in one step, its safer (for us, for now) to do it gradually.  Lets look at the following example

    >>> celsius_temp = 100
    >>> intermediate_value1 = 9.0 / 5
    >>> intermediate_value2 = intermediate_value1 * celsius_temp
    >>> fahrenheit_temp = intermediate_value2 + 32
    >>> fahrenheit_temp
    212.0

Which is the correct answer.  But what if we wanted to calculate this again, for 50 degrees?  75?  Clearly, that would be a lot of work.  Luckily, there is a solution!

## Functions
Python allows us to write functions, which are essentially pieces of code we want to repeat many times, without typing it many times.  Defining a function is simple

    def my_function():
        a = 1 + 1
        return a

Here we've defined a function called `my_function`.  You indicate something is a function by writing `def function-name():`.  You have to have each of those pieces in order to define a function.  Then, you have to write the function body.  Now Python uses indentation to differentiate code blocks - after it reaches that colon it assumes every line after it that is indented to a higher level than the function definition is part of the function body.  Within the function we've defined a variable `a` that is equal to `1 + 1`, and then we're returning the value of `a`.  This is important, because you can't access variables you create inside of a function from the outside.  Consider the following example

    >>> def my_function():
            a = 1 + 1
    >>> a
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    NameError: name 'a' is not defined.

That bit of nastiness you see there is an error - something happened that shouldn't have.  They look a little scary, but they'll be your best friend when you run into a bug in your code.  The best way to read these error messages is to start at either the top, or the bottom.  Here, we start at the bottom and see that we have something called a `NameError`, and more specifically the name `a` is not defined.  But why not?  We have it right there, in `my_function`!  And that is exactly the point - it only exists in `my_function`.  You can't get to the value, unless you `return` it.  Lets try that again.

    >>> def my_function():
            a = 1 + 1
            return a
    >>> my_function()
    2

Here, we've defined the same function but `return`ed the value.  Then we call the function by typing the name, and the value is `return`ed.  We could store that value in a variable as well if we wanted.

    >>> b = my_function()
    >>> b
    2

So lets take our converter formula and turn it into a function.

    >>> def celsius_to_fahrenheit():
            celsius_temp = 100
            fahrenheit_temp = (9.0 / 5) * celsius_temp + 32
            return fahrenheit_temp
    >>> celsius_to_fahrenheit()
    212.0

There!  Now we can repeat the process as many times as we want, without having to retype all that code.  However, this is still pretty bad because it only works for the value of 100!  Lets introduce something new.

## Parameters
Right now, our function doesn't take any arguments, or parameters.  If you think back to your math classes, when you had a function like `f(x) = 3 * x` you could give `f` any value for `x` and you could calculate the result.  Here, `x` is the argument to `f`.  We could code that function like this.

    >>> def f(x):
            return 3 * x
    >>> f(3)
    9

Here, we gave `f` a variable name inside of the parentheses - this is the name given to the parameter.  Then we could use the variable name inside of our function because it held the value of the parameter we gave it - in this case `3`.  Before going on, try to apply this to our `celsius_to_fahrenheit` function so it can take any number as an input.

No peeking!

    >>> def celsius_to_fahrenheit(celsius_temp):
            fahrenheit_temp = (9.0 / 5.0) * celsius_temp + 32
            return fahrenheit_temp
    >>> celsius_to_fahrenheit(100)
    212.0
    >>> celsius_to_fahrenheit(0)
    32.0

And now you have parameters.  There is just one more thing to learn in this lesson, and then we can see how this applies to web development!

## Python files
You've probably realized that using this loop isn't very useful for something you want to do over and over again.  Exit the Python interpreter, restart it, and then try to run your `celsius_to_fahrenheit` function again.

    >>> exit()
    $ python
    >>> celsius_to_fahrenheit(100)
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    NameError: name 'celsius_to_fahrenheit' is not defined.

Uh-oh!  We've got that pesky `NameError` again!  This is because the Python interpreter forgets everything when you close it.  Clearly, this isn't going to work for us.  Instead, we're going to make a Python file.

You're going to need a plain-text editor - something like Microsoft Word _will not work!_  My personal favorite is [SublimeText][1], however you can try a bunch of them before coming to a conclusion.  Once you have a text editor, open it up and make a new file called "first_program.py".  Then, type the following inside of it and save.

    def celsius_to_fahrenheit(celsius_temp):
        fahrenheit_temp = (9.0 / 5.0) * celsius_temp + 32
        return fahrenheit_temp

    print(celsius_to_fahrenheit(100))
    print(celsius_to_fahrenheit(0))

Next, find out where you saved your file to, and figure out what directory your command prompt is in.  For example, my computer starts the command prompt in the directory `C://Users/Dan/Desktop` and my file is saved in `C://Users/Dan/Desktop/CFTW`.  I can look at the files in my current directory with the command `ls` (`dir` if you're on a DOS prompt in Windows).  For example,

    $ ls

        Directory: C:\Users\Dan\Desktop

    Mode                LastWriteTime     Length Name                                                                      
    ----                -------------     ------ ----                                                                    
    -a---         3/25/2015   9:49 PM            CFTW

To move to a directory, just use the `cd` command

    $ cd CFTW
    $ ls                                                                     

        Directory: C:\Users\Dan\Desktop\CFTW

    Mode                LastWriteTime     Length Name                                                                      
    ----                -------------     ------ ----                                                                    
    -a---         3/25/2015   9:49 PM          0 first_program.py

Now that I'm in the correct directory, I can run my program

    $ python first_program.py
    212.0
    0.0

And it gives me the correct output.  Those `print` statements are how we display something to the screen from a Python file.  Before we could just type a calculation, or variable name, or function call, or whatever and it would display the result.  In a file though, we have to explicitly `print` it out.

## Moving on
Look over this and play around with it until you feel comfortable with what we've done so far.  Try to write another function that converts from fahrenheit to celsius, and try it from the interpreter and from a Python file.  When you feel ready, move onto your first web page!

  [1]: http://www.sublimetext.com/