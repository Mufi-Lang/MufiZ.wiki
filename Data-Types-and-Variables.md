# Declaring Variables

To declare variables, you will need to use the `var` keyword along with an identifier. 

```
// initializing variable with a value 
var a = 5;
// leaving uninitialized 
var b; // same as saying var b = nil; 
```

You also have the following assignment operators: 

- `+=` 
- `-=` 
- `*=` 
- `/=` 

# Data Types 

In Mufi Lang we have the following data types: 

**Primitives**: 
- integer (-1, 0, 1, ...) 
- double (1.0, 2.0, 3.0, ...)
- complex (complex(1, 3) => 1 + 3i)
- bool (true, false)
- nil 

**Object Types**: 
- string ("hello world")
- collections: 
  - array (init with array())
  - linked list (init with linked_list())
  - hash table (init with hash_table())
