The statement tokenzier directory is a directory that contains files for all the different types of expressions.

It contains: basic_tokenizer.rs        function_tokenizer.rs  tokenizer.rs
collection_tokenizer.rs   loop_tokenizer.rs      variable_tokenizer.rs
conditional_tokenizer.rs  tests.rs

In tokenzier.rs there is a function that takes a string and returns a vector of tokens. This function is called tokenize.

It will search through possible expressions and return the token which corrosponds to the expression.

the return value is ParseInfo which is a struct that contains the token and the "value" of the token and the number of characters that the token is to keep track of where in the expression to start next 

```
#[derive(Debug, PartialEq, Clone)]
pub struct ParseInfo {
    pub token: TokenTypes,
    pub chars_read: i32,
    pub value: String,
}
```
