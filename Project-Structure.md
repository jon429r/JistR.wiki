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
|--lib.rs
|-- main.rs
|-- node.rs
|-- token_type.rs
windows_setup.ps1
setup.sh
*.jist

All of the interpreting happens in the src directory. As in a cargo project this is where all of the src code goes. In the compilers directory this stores all the files for compiling different types of expressions. In the statement_tokenizer directory this stores all the code for tokenizing different expressions. Within the root of the src directory are some class definitions: ast.rs, base_variable.rs, collections.rs, functions.rs, function_map.rs, node.rs, and token_type.rs. These code files define the corrosponding structures. main.rs is the entry point of the project and compiler.rs is a routing functions used to bridge the gap between the tokenizer and compiler.

I will now go into detail what each of the files and directories do.