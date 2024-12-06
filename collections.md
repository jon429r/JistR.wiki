collections are defined in collection.rs

There are two collections by default in jist Arrays and dictionaries. Arrays function alot like Vectors in Rust and dictionaries function like you'd expect providing a way to store key value pairs. 

```
#[derive(Clone, Debug)]
pub struct Dictionary {
    pub name: String,
    pub values: Vec<(BaseTypes, BaseTypes)>,
    pub types: (BaseTypes, BaseTypes),
}
```

```
#[derive(Clone, Debug)]
pub struct Array {
    pub name: String,
    pub data: Vec<BaseTypes>,
    pub types: BaseTypes,
}
```

enums for collection specific functions are at the top of the file

ArrayFunctions: Push, Pop, Append, Remove, Get, Set, Print
DictionaryFunctions: Add, Remove, Get, Set, Keys, Values, Print

These Functions are called with dot notation

```foo.push(bar);```
