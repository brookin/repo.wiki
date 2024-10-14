> some tips

# iterator

```python
In [32]: from collections.abc import Iterable

In [33]: isinstance(iterB, Iterable)
Out[33]: True
```

## to_csv 引号问题

You could pass quoting=csv.QUOTE_NONE, for example:

```
>>> df.to_csv('foo.txt',index=False,header=False)
>>> !cat foo.txt
123,"this is ""out text"""
>>> import csv
>>> df.to_csv('foo.txt',index=False,header=False, quoting=csv.QUOTE_NONE)
>>> !cat foo.txt
123,this is "out text"
```

but in my experience it's better to quote more, rather than less.

## check object iterable

> Date: Oct 14, 2024
> 
> Refer: https://stackoverflow.com/questions/1952464/python-how-to-determine-if-an-object-is-iterable

Checking for `__iter__` works on sequence types, but it would fail on e.g. strings in Python 2. I would like to know the right answer too, until then, here is one possibility (which would work on strings, too):

```python
try:
    some_object_iterator = iter(some_object)
except TypeError as te:
    print(some_object, 'is not iterable')
```

The iter built-in checks for the `__iter__` method or in the case of strings the `__getitem__` method.

Another general pythonic approach is to assume an iterable, then fail gracefully if it does not work on the given object. The Python glossary:

> Pythonic programming style that determines an object's type by inspection of its method or attribute signature rather than by explicit relationship to some type object ("If it looks like a duck and quacks like a duck, it must be a duck.") By emphasizing interfaces rather than specific types, well-designed code improves its flexibility by allowing polymorphic substitution. Duck-typing avoids tests using type() or isinstance(). Instead, it typically employs the EAFP (Easier to Ask Forgiveness than Permission) style of programming.

```python
try:
   _ = (e for e in my_object)
except TypeError:
   print(my_object, 'is not iterable')
   
```
The collections module provides some abstract base classes, which allow to ask classes or instances if they provide particular functionality, for example:

```python
from collections.abc import Iterable

if isinstance(e, Iterable):
    # e is iterable

```
However, this does not check for classes that are iterable through `__getitem__`.


> Since Python 3.5 you can use the typing module from the standard library for type related things:

```python
from typing import Iterable


if isinstance(my_item, Iterable):
    print(True)
```