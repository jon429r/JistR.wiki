
# Compilers Directory  

The `compilers/` directory contains all the files responsible for compiling the different expressions in Jist. These files define the core logic for interpreting and compiling various types of expressions such as collections, conditionals, functions, loops, operations, and variables.  

## **Files in the Compilers Directory**  

1. **collection.rs**  
   Contains the logic for compiling array and dictionary expressions. This file defines how collections are interpreted and manipulated during compilation.  

2. **conditional.rs**  
   Handles the compilation of conditional expressions, such as `if`, `else`, and `elif` statements. This file includes the logic for evaluating conditions and branching code execution.  

3. **function.rs**  
   Manages the compilation of function definitions and calls. It handles both custom user-defined functions and standard library functions.  

4. **loops.rs**  
   Defines the compilation logic for loop expressions such as `for` and `while`. This file ensures that loops are correctly interpreted and executed.  

5. **operation.rs**  
   Handles arithmetic and logical operations (addition, subtraction, multiplication, division, etc.). It compiles expressions that involve binary or unary operators.  

6. **variable.rs**  
   Manages the compilation of variable declarations, assignments, and type checking. This file is responsible for handling variable scoping, types, and dynamic behavior.  

---

These files work together to provide the necessary infrastructure for compiling expressions in Jist, allowing the interpreter to evaluate and execute code effectively.

