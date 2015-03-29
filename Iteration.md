Don't proceed with this section until you're comfortable with Python collections.

## Collections, revisited
We've started talking about how to use collections such as lists, tuples, and dictionaries.  Hopefully you've seen how easy it is to group data.  Unfortunately, with what we have so far, there isn't a good way to look at every item in a collection.  Consider the following

```python
>>> my_list = [1, 2, 3]
>>> print(my_list)
[1, 2, 3]
>>> print(my_list[0])
1
>>> print(my_list[1])
2
>>> print(my_list[2])
3
```

Straightforward, right?  We have a list of three items and print the entire list, and then every item within the list.  What if we had a list whose size we didn't know?  How could we print every item in the list?  We could try to just keep increasing the index, but eventually we'll run out of things to print

```python
>>> print(my_list[3])
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```

So there must be a way to access every item, sequentially.  Luckily, Python provides us with a number of ways to handle this problem

### Loops
Python provides us with two types of loops - `while` and `for` loops.  We'll take those one by one

#### While loops
While loops have the form of

```python
while (condition):
    body
```

A while loop will continue to execute the body as long as the condition is 'truthy'.  For example, the following

```python
i = 10
while (i > 0)
    print(i)
    i -= 1
```

Will print the numbers 10 to 1 in descending order.  But be careful - it is possible to have an infinite loop (one that never ends).  These are almost always bad

```python
i = 10
while (i > 0)
    print(i)
```

See the mistake?  This never makes `i` smaller, and will print `10` forever (or until it crashes or you force it to end).  While loops are most useful when you only know a condition, and not the number of times something will execute.

#### For loops
For loops are a lot like while loops, except the iteration happens on its own.  They have the structure

```python
for loop_variable in iterable:
    body
```

Here, the number of times the body is executed is equal to the number of items in the iterable.  There are two common uses of for loops.  The first is if you want something to execute a certain number of times

```python
for i in range(10):
    print(i)
```

`range(n)` is a builtin Python function that returns a list from `0` to `n-1` (for a total of `n` items).  You can also provide a starting point with `range(start, end)` or even a step size `range(start, end, size)`.  For example, if you wanted to count to ten by two, you could do

```python
for i in range(0, 11, 2):
    print(i)
```

which should output `0, 2, 4, 6, 8, 10` in that order.

The other common usage of for loops is to look at every item in an iterable.  You might notice that the method we just looked at did exactly this - `range()` returns an iterable, and we look at every item inside of it.  This is a more general case however, and would look more like this

```python
for char in "some_string":
    print(char)
```

which will print out each of the characters in `"some_string"` one by one.

### Iterables
What this all means is that things you can loop over (i.e. collections) are all *iterable* - meaning they can be iterated over.  Later we'll talk about special Python objects called iterators that (you guessed it) are designed for iteration!  Before we move on to how to apply these principles to your website, however, we'll talk about one last thing: comprehensions.

#### Comprehensions
There are many different programming paradigms (the way they approach computation).  The most common are the imperative, object-oriented, and functional paradigms.  Most modern languages borrow from all of these paradigms, however.  Python is an object-oriented language with many functional programming concepts.  One of those is comprehensions, which are an easy way to generate iterables in a single line.  Suppose we wanted to make a list of even numbers (and not just call `range`).  Consider this (contrived) example

```python
even_numbers = []
for i in range(100):
    if i % 2 == 0:
        even_numbers.append(i)
```

This will give us all even numbers from `0` to `98`.  But that is a fair bit of code for such a simple task, so we can use a list comprehension instead

```python
even_numbers = [number for number in range(100) if number % 2 == 0]
```

Lets break that down.  A comprehension consists of 3 main parts - the loop, the condition, and the result

```python
even_numbers = [
                number                     # This is the result
                for number in range(100)   # This is the loop
                if number % 2 == 0         # This is the condition
                ]
```

For every item in the loop, the result is added to the list if the condition is true.  There are also dictionary comprehensions.  Suppose we want a dictionary where we can get letters from numbers (in alphabetical order).  Easy-peasy:

```python
alphabet = {number+1: char(number + 97) for number in range(26)}
```

This will give us a dictionary that maps from numbers to lower case letters.  Notice that we don't have a condition - only the result and the loop is necessary for a comprehension.

Congratulations!  You've learned the basics of iterables and iteration