As the entry point of the project this is where I will start explaining the code I will then try to maintain this type of order to hopefully reduce confusion.

The main job of this file is the parse the file input code.

The parse_file function does this:

it works by walking through the source code line by line using the parse_lines helper function to make sure single and multiline comments are grouped on the same line as well as grouping lines together that are grouped by brackets and braces to simplify things later. A simple line ends with semi colon while a line containing brackets or braces will make sure all of the corresponding groupings are closed or it will throw and error.

Next in the parse files function the source code is tokenized then turned into the corresponding ast nodes before the ast tree is built depending on the type and routed to the compiler. After compilation errors that occur during compilation are handled within the parse file and main function. This happens until all lines are completed.

Extra Functions:

There is a rudimentary REPL defined for this project. It has a simple history system which makes it very buggy and hard to use. It may be disabled in newer builds but the functions are still there including the parse_token function which should not be confused with parse_file or parse_line as it is only used by the REPL.

Before tokenizing happens there are some simple checks to make sure the file exists and it is a .jist file and at the bottom of the file there are tests to ensure functionality.