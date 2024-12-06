
# Project Structure  

The source code for JistR is organized in the `src` directory, following the structure of a typical Cargo project. All the interpreting and core functionality happens here. Below is an overview of the project's directory structure and its purpose.  

```plaintext
src/
|-- compilers/
|---- collection.rs
|---- conditional.rs
|---- function.rs
|---- loops.rs
|---- operation.rs
|---- variable.rs
|-- statement_tokenizer/
|---- basic_tokenizer.rs
|---- collection_tokenizer.rs
|---- conditional_tokenizer.rs
|---- function_tokenizer.rs
|---- loop_tokenizer.rs
|---- tests.rs
|---- tokenizer.rs
|---- variable_tokenizer.rs
|-- ast.rs
|-- base_variables.rs
|-- collection.rs
|-- function.rs
|-- globals.rs
|-- highlighter.rs
|-- lib.rs
|-- main.rs
|-- node.rs
|-- token_type.rs
windows_setup.ps1
setup.sh
*.jist
```

---

## **Overview of Directories and Files**

### **src/**  

This is the root directory for all source code in the project.  

- **`compilers/`**  
  Contains files for compiling different types of expressions. Each file is dedicated to a specific category, such as:  
  - `collection.rs`: Handles collections like arrays and dictionaries.  
  - `conditional.rs`: Manages conditional expressions.  
  - `function.rs`: Processes functions.  
  - `loops.rs`: Handles loops.  
  - `operation.rs`: Deals with operators and expressions.  
  - `variable.rs`: Compiles variable-related expressions.  

- **`statement_tokenizer/`**  
  Stores code for tokenizing various expressions. Each tokenizer is specific to an expression type:  
  - `basic_tokenizer.rs`: Handles basic tokenization.  
  - `collection_tokenizer.rs`: Tokenizes collections.  
  - `conditional_tokenizer.rs`: Tokenizes conditional expressions.  
  - `function_tokenizer.rs`: Tokenizes functions.  
  - `loop_tokenizer.rs`: Tokenizes loops.  
  - `variable_tokenizer.rs`: Tokenizes variables.  
  - `tokenizer.rs`: The core tokenizer module.  
  - `tests.rs`: Contains test cases for tokenization.  

---

### **Root Files in src/**  

- **`ast.rs`**  
  Contains deprecated code for crafting ASTs. No longer in active use.  

- **`base_variables.rs`**  
  Defines the base variable types used throughout the language.  

- **`collection.rs`**  
  Defines collection structures like arrays and dictionaries.  

- **`function.rs`**  
  Contains function-related implementations and utilities.  

- **`globals.rs`**  
  Handles global variables and constants.  

- **`highlighter.rs`**  
  Syntax highlighting functionality for the language. Not in use at the moment.  

- **`lib.rs`**  
  Standard library entry point.  

- **`main.rs`**  
  The program's entry point. Responsible for bootstrapping and executing the interpreter.  

- **`node.rs`**  
  Defines the `ASTnode` enumeration and its related functions.  

- **`token_type.rs`**  
  Manages token types and their categorization.  

---

### **Other Files**  

- **`windows_setup.ps1`**  
  A setup script for Windows environments.  

- **`setup.sh`**  
  A setup script for Linux and macOS environments.  

- **`*.jist`**  
  Example Jist scripts for testing and showcasing language features.  

---

## **Next Steps**  

In the following pages, we’ll dive deeper into each directory and file, explaining their roles and implementations in detail. This includes insights into how components interact, design decisions, and potential areas for improvement.

