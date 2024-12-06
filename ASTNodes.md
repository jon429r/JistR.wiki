
# AST Nodes

Abstract Syntax Tree (AST) nodes are a fundamental part of any programming language. They represent the translation of source code into a structure that the computer can process and understand.

---

## Implementation

The implementation of AST nodes in JistR resides in the `node.rs` file.  

> **Note:** If you come across `ast.rs`, this is a deprecated module. It contains an older implementation for crafting an AST tree, which was eventually scrapped in later versions.

---

### **ASTnode Enumeration**  

The `ASTnode` enum in `node.rs` defines all possible AST node types. This structure currently includes tokens like **Right and Left Curly Brace** or **Bracket**, but these will be removed in future iterations as parsing techniques are refined.  

---

### **Functionality**  

Below the enumeration, you will find:  

1. **Node Implementations**  
   Each node type has an implementation to handle its specific functionality.  

2. **`match_token_to_node` Function**  
   This function takes in a token and maps it to the appropriate AST node, enabling the translation of tokens into usable sequences for further processing.

3. **Helper Functions**  
   At the top of `node.rs`, there are two helper functions:  
   - **To** and **From** Conversion Functions  
     These functions convert data to and from a custom base type implementation, which will be discussed in more detail later in the wiki.

---

This modular structure allows for scalability and refinement as the language evolves. Future updates will streamline the AST to make parsing more efficient.

