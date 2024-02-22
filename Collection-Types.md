# Dynamic Arrays 

A dynamic array is an array that will continually grow as more elements are pushed into it. 
To initialize an array, use the `array()` function. 

```
var arr = array();
```
## Array Functions 

To push elements, you will need to use the `push()` function which has the form `push(<array/linked_list>, .... <values>)`

```
push(arr, 1, 2, 3, 4, 5, 6);
print arr;
// [1, 2, 3, 4, 5, 6]
```

To pop elements from the back of the list, you need to use the `pop()` function which either takes an array or linked list. 

```
var popped = pop(arr);
print popped;
// 6
```

While we can't do traditional indexing like `arr[i]` yet, we do provide indexing use the `nth()` function which takes an array, and index, and will return the appropriate value. 

For our example, we will also show `len()` which takes any of the collection types, and will return its count. 

```
for(var i = 0; i < len(arr); i++){
   print nth(arr, i);
}
// 1
// 2
// 3 
// 4
// 5
// 6
```

To check if an array is empty, you may use the `is_empty()` function: 
```
print is_empty(arr);
// false
```

To sort an array, (internally we use `qsort` for arrays, and merge sort for linked list), you may use the `sort()` function. 
```
sort(arr);
```

To check if two arrays or linked lists are equal to eachother, you may use the `equal_list()` function. 
```
var arr2 = array();
push(arr2, 1, 2, 3, 4, 5);
print equal_list(arr, arr2);
// true
```

To check if an element is in a collection type, you may use the `contains()` function. 

```
print contains(arr, 7);
// false
```

If you would like to create an array with a given range [a, b), then you can use the `range()` function. 
```
var r = range(1, 10);
print r;
// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

To reverse a list you can use the `reverse()` function: 
```
reverse(r);
print r;
// [9, 8, 7, 6, 5, 4, 3, 2, 1]
```

# Linked List 
Linked list in Mufi are Doubly Linked List and offer the same functions found in array (apart from `nth()`), with the additions of `push_front()` and `pop_front()`. 
To create a linked list, you can use the `linked_list()` function. 

# Hash Table 
A hash table in Mufi is a data structure that contains a string key and anytype value. To create a new hash table, you can use the `hash_table()` function. 

You can use the following functions: 
- To insert: `put(table, key, val)` 
- To retrieve: `get(table, key)`
- To remove: `remove(table, key)` 
 


