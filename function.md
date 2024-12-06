There are two main files that handle the definition of the function class

They are function.rs and function_map.rs

function.rs contains the code for the actual function structure as shown:

#[derive(Clone, Debug)]
```
pub struct Function {
    pub name: String,
    pub return_type: BaseTypes,
    pub arguments: Vec<Variable>,
    pub body: Vec<ASTNode>,
}```

This function is used when a user defines there own custom functions

There is also an enumeration defined in the function.rs file called FunctionTypes

This is an enumeration I would like to restructure but currently it defines all the different types of functions that are allowed. They include Array and Dictionary specific functions like add, remove, pop and push. Also functions with different parameter types and return types. This will be restructed in the future to use generics but currently it contains types like: DoubleFloatArrayFn which is for a function which takes in 2 floats and returns an array.

Now to move to function_map.rs

This file is incharge of the stacks which contain callable functions. This includes the standard functions, user functions and type specific functions. The main functions are:

max, min, add, sub, mult, divide, floor, ceil, round, rand, print, printlen, abs, pow, sqrt, log, sin, cos, tan, concat, to_uppercase, to_lowercase, trim, input, read, write, range

These are what each of the functions do:

...

The functions are actually defined in rust instead of Jist which was done for the sake of time and complexity.
