
# Base Types and Variables  

The `base_variables.rs` file contains the implementation of basic types and variables for the Jist programming language.  

---

## **Variable Structure**  

The structure for variables is defined as follows:  

```rust
#[derive(Debug, Clone)]
pub struct Variable {
    pub name: String,
    pub value: BaseTypes,
    pub var_type: BaseTypes,
}
```


---

## **Implementation Details**  

After defining the `Variable` struct, its implementation is provided. This includes methods and logic to handle dynamic type conversions.  

### **Dynamic Typing**  

Jist uses dynamic typing, which allows variables to adapt their values to match the declared type (`var_type`). This ensures type safety while maintaining flexibility. Examples of type conversions include:  
- **Casting Characters to Strings**:  
  A `char` assigned to a `StringWrapper` variable will automatically be converted to a string.  

- **Converting Integers to Floats**:  
  Assigning an integer (`Int`) to a `Float` variable will convert the value seamlessly.  

This dynamic behavior simplifies development while avoiding unnecessary type errors.  

---

## **BaseTypes Enum**  

The `BaseTypes` enum is defined under the `Variable` implementation. It represents all the fundamental data types supported by Jist.  

### **Supported Types**:  
1. **Int**  
   Represents integer values. Example: `42`  

2. **Float**  
   Represents floating-point numbers. Example: `3.14`  

3. **StringWrapper**  
   Represents string values. Named `StringWrapper` to avoid conflicts with Rust’s reserved `String` keyword.  
   Example: `"Hello, World!"`  

4. **Bool**  
   Represents boolean values. Example: `true` or `false`  

5. **Char**  
   Represents a single character. Example: `'A'`  

6. **Null**  
   Represents null or uninitialized values. Used to indicate the absence of a value.  

---

## **Example Usage**  

Here’s an example of how variables and `BaseTypes` are used:  

```rust
let variable = Variable {
    name: "myVar".to_string(),
    value: BaseTypes::Int(42),
    var_type: BaseTypes::Float,
};

// Dynamic typing ensures the value is converted to match `var_type`.
println!("{:?}", variable.value); // Output: BaseTypes::Float(42.0)
```

## Notes on StringWrapper:

The StringWrapper type is used in place of ```String``` because ```String``` is a protected keyword in Rust.
It behaves identically to a regular string but avoids naming conflicts in the language implementation.
