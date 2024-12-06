
## **token_types.rs**

The `token_types.rs` file defines the types of available tokens used for parsing source code. This file acts as a bridge between the raw source code and the machine-readable `ASTNode` structures that are essential for interpreting and compiling the code.

### **Token Types Structure**

The tokens defined in this file are used to categorize various parts of the source code, such as keywords, operators, identifiers, and literals. Each token corresponds to a specific piece of the source code, helping the interpreter understand its meaning and structure.

While the current implementation includes many token types, I plan to improve the system by removing unneeded tokens. Over time, I have discovered that some of the tokens are redundant 

```rust
pub enum TokenTypes {
  //...
}

