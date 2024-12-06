
## **statement_tokenizer Directory**

The `statement_tokenizer` directory contains files that handle the tokenization of different types of expressions in Jist. It is essential for parsing and processing user input into a form that the interpreter can work with.

### **Files in the statement_tokenizer Directory**

The directory contains the following files:
- **basic_tokenizer.rs**: Handles basic expressions and tokenization logic.
- **function_tokenizer.rs**: Manages tokenization for function-related expressions.
- **tokenizer.rs**: Contains the main tokenization logic and functions.
- **collection_tokenizer.rs**: Tokenizes collection-related expressions, such as arrays and dictionaries.
- **loop_tokenizer.rs**: Tokenizes loop-related expressions such as `for` and `while` loops.
- **variable_tokenizer.rs**: Deals with variable-related expressions and tokenization.
- **conditional_tokenizer.rs**: Tokenizes conditional expressions like `if`, `else if`, and `else`.
- **tests.rs**: Contains unit tests to verify the correctness of the tokenizer functions.

---

### **tokenizer.rs**

In `tokenizer.rs`, there is a function called `tokenize` that is responsible for parsing a string and returning a vector of tokens. The `tokenize` function searches through possible expressions in the input string and matches the tokens to the corresponding expression.

The function returns a `ParseInfo` struct, which contains information about the token and its value, as well as the number of characters that the token spans. This helps to track the position in the input string to continue processing the next expression after the token.

### **ParseInfo Struct**

The `ParseInfo` struct is defined as follows:

```rust
#[derive(Debug, PartialEq, Clone)]
pub struct ParseInfo {
    pub token: TokenTypes,
    pub chars_read: i32,
    pub value: String,
}

