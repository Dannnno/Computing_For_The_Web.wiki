Make sure you're comfortable with everything we've learned about Python so far before starting this section.

## Collections
You've probably realized that you don't always want to deal with single data points - in fact it is very common that you'll want to work with a group of numbers, or strings, or whatever.  Python provides a number of data types to store represent collections, and I'll walk you through the three most common ones first.

### Lists
Lists are the de facto collection data type.  They serve as, well, lists of things.  They have an internal order, and allow duplicates.  Here's an example with the Python interpreter:


```python
>>> my_list = [1, 2, 3]
>>> your_list = [4, 5, 6]
>>> a_list = list(1)
>>> a_list
[1]
>>> string_list = list("list")
>>> string_list
['l', 'i', 's', 't']
```

Its pretty easy to make a list - just enclose some comma separated values in square brackets `[]`.  You can also take a single value, or an iterable (we'll talk about this later) and use the `list` function to get a list from them.

### Tuples
Tuples are just like lists, except they're immutable - that means they can't be changed.  You make them basically the same way you do lists

```python
>>> a_tuple = (1, 2, 3)
>>> another_tuple = 1, 2, 3
>>> last_tuple = tuple('tuple')
```

The big difference is that I can't change any of these now that I have them, but I could change a list if I wanted to.

### Dictionaries