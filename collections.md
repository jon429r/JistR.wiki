
# Collections  

Collections are defined in the `collection.rs` file.  

Jist provides two default collection types:  
1. **Arrays**  
   - Arrays function similarly to Vectors in Rust, offering a dynamic, resizable array type.  
2. **Dictionaries**  
   - Dictionaries store key-value pairs and function as you would typically expect in programming languages.  

---

## **Structures**  

### **Dictionary**  

The structure for a dictionary is defined as:  

```rust
#[derive(Clone, Debug)]
pub struct Dictionary {
    pub name: String,
    pub values: Vec<(BaseTypes, BaseTypes)>,
    pub types: (BaseTypes, BaseTypes),
}
```
---

## **Array**  

The structure for an array is defined as:  
```rust
#[derive(Clone, Debug)]
pub struct Array {
    pub name: String,
    pub data: Vec<BaseTypes>,
    pub types: BaseTypes,
}
```


---

## **Collection-Specific Functions**  

At the top of the `collection.rs` file, enums are defined to represent the specific functions available for each collection type.  

### **ArrayFunctions**  
The functions for working with arrays are:  
- `Push`: Adds an element to the end of the array.  
- `Pop`: Removes the last element from the array and returns it.  
- `Append`: Adds an element to the end of the array (similar to `Push`).  
- `Remove`: Removes an element from the array at a specified index.  
- `Get`: Retrieves an element from the array at a specified index.  
- `Set`: Sets the value of an element at a specified index.  
- `Print`: Prints the contents of the array.  

### **DictionaryFunctions**  
The functions for working with dictionaries are:  
- `Add`: Adds a new key-value pair to the dictionary.  
- `Remove`: Removes a key-value pair from the dictionary by key.  
- `Get`: Retrieves the value for a specified key.  
- `Set`: Sets the value for a specified key.  
- `Keys`: Returns a list of all keys in the dictionary.  
- `Values`: Returns a list of all values in the dictionary.  
- `Print`: Prints the contents of the dictionary.  

---

## **Function Usage**  

These collection-specific functions are called using **dot notation**. This style of function call is simple and consistent with other programming languages, making it easy to use.  

### **Example Usage**  

Here’s how you would call the functions in practice:  

```jist
foo.push(bar);  // Adds 'bar' to the array 'foo'
dict.add(key, value);  // Adds the key-value pair to the dictionary 'dict'
```

This functionality allows users to work with collections in a natural and intuitive way, ensuring that both arrays and dictionaries are flexible and easy to manage in Jist.
