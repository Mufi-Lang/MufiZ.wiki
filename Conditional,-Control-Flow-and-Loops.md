# Operators 
- `>` 
- `<` 
- `<=` 
- `>=` 
- `==` 
- `and` 
- `or` 

# Control Flow 
You may handle conditions using the `if/else` statements, and adding branches with `else if` statements 

```
if( 6 > 7 ) {
   print "thats crazy";
} else if (8 < 9) {
   print "okay";
} else {
   print "maybe not";
}
```

# Loops 
To loop, you may use a `while` or `for` loop. The `while` loop will execute until a condition is met, while `for` will iterate 
through a condition in C-style. 

```
// while 
var sum = 0;
var index = 0;
var a = array();
push(a, 1, 2, 3, 4);

while(index < len(a)){
  sum += nth(a, index);
  index++;
}
```

```
// for 
var sum = 0;
var a = array();
push(a, 1, 2, 3, 4);

for(var i=0; i < len(a); i++){
   sum += nth(a, i);
}
```