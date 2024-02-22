To create a function, you must use the `fun` keyword. The syntax of a function is as follows: 

```
fun <ident>(<params, ...>){
// do something 
return something;
}
```

Consider a simple adding program (found in `tests/add.mufi`): 
```
fun add(a, b){
    return a + b;
}

print add(1, 2);
print add("hello ", "world");
```
In this example, we take two parameters, a and b, and we use the `return` keyword to return the result of a and b adding. 

```
$ mufiz -r tests/add.mufi
3
hello world
```