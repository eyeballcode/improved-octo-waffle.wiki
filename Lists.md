This is the documentation for the `List` class

#Constructor:

Lists can be created like this:

    List()

This gives you a blank list (`[]`)

You could pass in arguments, and they get added in in the order you put:

    List(1, 2, 3) # [1, 2, 3]

Or, if you have an existing array, you can also add it in:

    List(4, 5, 6, array=[1, 2, 3]) # [1, 2, 3, 4, 5, 6]

Note that using `array` will put the array before the other arguments

Or, to create an array with `n` length, you can use `length`:

    List(length=5) # [None, None, None, None, None]

#Getting the whole array

`get_array()`

This is simple:

    List(1, 2, 3).get_array() # [1, 2, 3]

#Getting items

`get_item(index)`

Use [standard slice notation](http://stackoverflow.com/a/509295/3278662) or just pass an index

    array = List(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    array.get_item(0) # 1
    array.get_item(9) # 10
    array.get_item('5') # 6
    array.get_items(':') # [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    array.get_items('1:5') # [2, 3, 4, 5]
    array.get_items('::-1') # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

#Swapping Items

`swap(first, second)`

You can swap 2 items in a list as so:

    List('I', 'am', 'awesome', 'quite').swap(2, 3)

#Removing Items

`remove(index)`

You can remove an item by passing its index

    List(1, 2, 3, 4, 5).remove(4) # Now is [1, 2, 3, 4]

This will not do anything if the index is out of range

#Adding Items

`add(item[, index])`

You can add items with optional indexes

    List(1, 2, 3, 4).add(5) # Now is [1, 2, 3, 4, 5]
    List(2, 3, 4, 5).add(1, 0) # Now is also [1, 2, 3, 4, 5]

#Reverse the array

`reverse()`

Really just this:

    List(1, 2, 3, 4, 5).get_item('::-1') # [5, 4, 3, 2, 1]
    List(1, 2, 3, 4, 5).reverse()

#Moving blocks

`move(start, end, new_index)`

Note than `end` is non inclusive

You can move blocks of the list at once

    List(2, 3, 4, 5, 1).move(0, 4, 4) # [1, 2, 3, 4, 5]

#Map, Filter and Reduce

`map(function)`
`filter(function)`
`reduce(function[, initializer])`

Map is applying the function to every element:

    List('olleH', 'dlrow').map(lambda item: ''.join(list(item)[::-1])) # ['Hello', 'world']
    List(1, 2, 3, 4, 5, 6).map(lambda item: pow(item, 2)) # [1, 4, 9, 16, 25, 36]

Filter is filtering the array:

    import math
    List(1, 9, 16, 25, 36, 12).filter(lambda item: math.sqrt(item) == int(math.sqrt(item))) # [1, 9, 16, 25, 36] 

Reduce is a way of running a function on every element, but unlike map you don't modify the array, and instead return a value to add to `initializer`.
If initializer is not passed it is 0 by default
Here's an example of summing an array

    List(1, 2, 3, 4).reduce(lambda accumulated, element: accumulated + element) # 10 (1 + 2 + 3 + 4)

Or, joining strings:

    List('Hello', 'world', 'everyone').reduce(lambda accumulated, element: accumulated + (' ' if accumulated != '' else '') + element, '') # 'Hello world everyone'