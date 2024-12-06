
---

## **main.rs**

As the entry point of the project, this is where I will start explaining the code. I will try to maintain this type of order to reduce confusion for future explanations.

The main job of this file is to **parse the file input code**.

### **parse_file Function**

The `parse_file` function is responsible for parsing the source code file. It works by walking through the code **line by line**, using the `parse_lines` helper function to ensure that:
- Single-line and multi-line comments are grouped properly.
- Lines that are grouped together by brackets and braces are handled appropriately.

A **simple line** ends with a semicolon (`;`), while a **line containing brackets or braces** ensures that all corresponding groupings are closed. If any of these groupings are mismatched, the function will throw an error.

Once the lines are parsed, the source code is **tokenized** and then turned into the corresponding **AST nodes**. Afterward, an AST tree is built, which is then routed to the compiler based on the type of code being processed.

### **Error Handling**

Compilation errors that occur during the parsing process are handled within both the `parse_file` and `main` functions. These errors will be caught and appropriately displayed until all lines are processed.

---

### **Extra Functions**

The `main.rs` file also defines a **rudimentary REPL** (Read-Eval-Print Loop) for interactive use. This REPL has a **simple history system**, though it is very buggy and difficult to use. It may be disabled in newer builds, but the functions are still present. These include the `parse_token` function, which should not be confused with `parse_file` or `parse_line`. The `parse_token` function is specifically used by the REPL for tokenizing user input.

---

### **File Checks and Tests**

Before tokenization happens, there are a few checks:
1. The function ensures that the file exists.
2. It confirms that the file has a `.jist` extension, validating the file type before further processing.

At the bottom of the `main.rs` file, there are **tests** to ensure that all functionality works as expected. These tests verify that the parsing, tokenizing, and compilation processes behave correctly under various conditions.

---

