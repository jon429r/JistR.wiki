The basetypes.rs file contains my implementation of basic types and variables

the variable structure is as follows
```#[derive(Debug, Clone)]
pub struct Variable {
    pub name: String,
    pub value: BaseTypesm
    pub var_type: BaseTypes,
}```

This structure is followed by the implementation of the structure.

I made variables to be dinamic so jist will try to modify the value of the variable to match the variable type. It will cast chars to strings, ints to floats, etc. 

BaseTypes are also defined under the variable implementation
There are six base types:
Int, Float, StringWrapper, Bool, Char, Null

Note: StringWrapper would be named string but ```String``` is a protected keyword in rust
