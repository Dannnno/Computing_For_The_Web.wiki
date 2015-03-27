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

Its pretty easy to make a list - just enclose some comma separated values in square brackets `[]`.  You can also take a single value, or an iterable (we'll talk about this later) and use the `list` function to get a list from them.  You can also get values from a list pretty easily if you know their "index", or position, within the list.  The one tricky thing is that lists index from `0`, not `1`.  You can also index from the back of the list, starting at `-1`.  For example,

```python
>>> my_list = [1, 2, 3]
>>> my_list[0]
1
>>> my_list[1]
2
>>> my_list[-1]
3
>>> my_list[-2]
2
```

You can change the items inside of a list using indexing as well

```python
>>> my_list = [1, 2, 3]
>>> my_list[1] = 100
>>> my_list
[1, 100, 3]
```

You can add items to the list using the `append`, `extend` and `insert` functions

```python
>>> my_list = [1, 2, 3]
>>> my_list.append(4)
>>> my_list
[1, 2, 3, 4]
>>> my_list.extend([5, 6, 7])
>>> my_list
[1, 2, 3, 4, 5, 6, 7]
>>> my_list.insert(3, 100)
>>> my_list
[1, 2, 3, 100, 4, 5, 6, 7]
```

The `append` function takes a single object and adds it to the end of the list.  The `extend` function takes an iterable (we'll explain this soon) and `append`s each item to the end of the list.  The `insert` function takes an index and a value and puts the value at that index, and shifts everything after it down by one index.

You can also remove values by using the builtin function `del`, or the `list` methods `remove` and `pop`.

```python
>>> my_list = [1, 2, 3, 4, 5]
>>> del my_list[0]
>>> my_list
[2, 3, 4, 5]
>>> my_list.pop()
2
>>> my_list
[3, 4, 5]
>>> my_list.pop(-1)
5
>>> my_list
[3, 4]
>>> my_list.remove()
>>> my_list
[4]
>>> my_list.remove(4)
>>> my_list
[]
```

`del` will delete the item at the given index.  `pop` will remove and return the first item if no index is provided, or the item at the given index.  `remove` will remove an item if it is present in the list (it removes based on value, not index).  They fail if the index or value is invalid

```python
>>> my_list = [3]
>>> my_list.pop(2)
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
IndexError: pop index out of range
>>> my_list.pop()
>>> my_list.pop()
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
IndexError: pop from empty list
>>> my_list.remove(3)
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
ValueError: list.remove(x): x not in list
```

### Tuples
Tuples are just like lists, except they're immutable - that means they can't be changed.  You make them basically the same way you do lists

```python
>>> a_tuple = (1, 2, 3)
>>> another_tuple = 1, 2, 3
>>> last_tuple = tuple('tuple')
```

And you can also access them by index

```python
>>> a_tuple = (1, 2, 3)
>>> a_tuple[0]
1
```

But don't try to change them

```python
>>> a_tuple = (1, 2, 3)
>>> del a_tuple[0]
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object doesn't support item deletion
```

### Dictionaries
Dictionaries are one of my personal favorite data structures.  If you've ever used other programming languages you may know these as hash maps or hash tables.  Dictionaries are Python's primary mapping type - meaning they provide an easy translation from some input to an output.  Suppose you wanted to associate people's names with their phone numbers.

```python
>>> phone_dict = {
                  'Dan': '123-456-7890',
                  'John': '098-765-4321',
                  'Mary': '154-836-5583'
                  }
```

You don't access them by index, but rather by key.

```python
>>> phone_dict['Dan']
'123-456-7890'
>>> phone_dict['Dan'] = '234-234-2351'
>>> phone_dict['Dan']
'234-234-2351'
>>> phone_dict['Sarah'] = '984-432-1238'
>>> phone_dict['Sarah']
'984-432-1238'
>>> phone_dict['Lila']
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
KeyError: 'Lila'
```

You can also `pop` by key
```python
>>> phone_dict.pop('Dan')
'234-234-2351'
>>> phone_dict['Dan']
Traceback (most recent call last)
  File "<stdin>", line 1, in <module>
KeyError: 'Dan'
```

### Mutability
This is one of the hardest things for new Python programmers to understand - mutable objects can be mutated inside of functions.  Make a file called "mutability.py" and type in the following:

```python
from __future__ import print_function

my_list = [1, 2, 3]
my_tuple = (1, 2, 3)
my_dict = {1: 'a', 2: 'b', 3:'c'}

def test_mutability(some_iterable):
	if some_iterable != my_tuple:
		some_iterable[2] = 'd'
	else:
		some_iterable += (5, 3, 6)
	return some_iterable

print(my_list, test_mutability(my_list), my_list)
print(my_tuple, test_mutability(my_tuple), my_tuple)
print(my_dict, test_mutability(my_dict), my_dict)
```

and then run the file.  You should get an output like

```python
Original values: [1, 2, 3] (1, 2, 3) {1: 'a', 2: 'b', 3: 'c'}
Mutated list: [1, 2, 'd'] [1, 2, 'd']
Unmutated tuple: (1, 2, 3, 5, 3, 6) (1, 2, 3)
Mutated dictionary: {1: 'a', 2: 'd', 3: 'c'} {1: 'a', 2: 'd', 3: 'c'}
```

Our mutable data structures (list and dictionary) were changed inside of the function, even though we didn't directly change them!  This is explained pretty well by [this post][1] that I encourage you to read.  If you don't have the time, just remember that mutable objects aren't always safe to use as function parameters.

Congratulations!  With this you should be ready to start using collections in your programs!  Next up is iterables and iteration.

  [1]: http://www.jeffknupp.com/blog/2012/11/13/is-python-callbyvalue-or-callbyreference-neither/
