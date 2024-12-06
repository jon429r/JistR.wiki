
# Function Handling in Jist

There are two main files responsible for the definition and management of functions in Jist: **function.rs** and **function_map.rs**.

---

## **function.rs**  

The `function.rs` file contains the actual structure and functionality for defining functions in Jist.  

### **Function Structure**

The `Function` structure is used to define custom user functions in Jist. It is represented as:

```rust
#[derive(Clone, Debug)]
pub struct Function {
    pub name: String,
    pub return_type: BaseTypes,
    pub arguments: Vec<Variable>,
    pub body: Vec<ASTNode>,
}

---

### **FunctionTypes Enumeration**

In `function.rs`, there is an enumeration called `FunctionTypes`. This enum defines all the different types of functions allowed in Jist. The current implementation defines various function types for arrays, dictionaries, and other expressions, such as:
- **Array-specific functions** like `push`, `pop`, `add`, `remove`.
- **Dictionary-specific functions** such as `set`, `get`, `keys`, `values`.
- Functions with different parameter types and return types, for example, `DoubleFloatArrayFn`, which is for functions that take two floats and return an array.

Currently, `FunctionTypes` uses hardcoded types for different function signatures, but it is planned to be restructured in the future to support **generics**. This would allow functions to be more flexible and reusable across different data types and parameter structures.

---

## **function_map.rs**

The `function_map.rs` file is responsible for managing the stacks of callable functions. This includes:
- **Standard Library functions** (like `max`, `min`, `add`, `sub`, etc.)
- **User-defined functions** (functions that users define in their code)
- **Type-specific functions** (such as those for arrays and dictionaries)

### **Standard Functions**

The following is a list of the standard functions available in Jist. These functions are pre-defined and are written in Rust for the sake of time and complexity:

- **max**, **min**: Find the maximum or minimum of two values.
- **add**, **sub**, **mult**, **divide**: Perform arithmetic operations.
- **floor**, **ceil**, **round**: Round a float to the nearest integer, floor it, or round up.
- **rand**: Generate a random number.
- **print**, **printlen**: Print data or print the length of a string.
- **abs**: Get the absolute value of a number.
- **pow**, **sqrt**, **log**: Mathematical functions for power, square root, and logarithms.
- **sin**, **cos**, **tan**: Trigonometric functions.
- **concat**: Concatenate two strings.
- **to_uppercase**, **to_lowercase**, **trim**: String manipulation functions.
- **input**, **read**, **write**: File and input/output operations.
- **range**: Generate a range of numbers.

These functions are implemented in Rust and mapped to Jist through the `function_map.rs` file, which links the function names to their corresponding implementations in Rust.

--- 

The **function_map.rs** file helps bridge the gap between the Jist language and the underlying Rust functions. The functions are callable using their names within Jist code and are executed when invoked. This separation of function handling allows for a more structured and modular approach to managing functions within Jist.

