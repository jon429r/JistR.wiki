Ast nodes are a fundimental part of any programming language. They are the translation of source code into a way that the computer can understand

My implementation of these happens in node.rs

note: if you see ast.rs this is not a used module it contains some old code for crafting a ast tree that was scrapted in later versions

This file contains an enumeration called ASTnode which contains all of the possible ast nodes. I plan to trim this down by removing things like Right and left curly brace and bracket as i refine my parsing techniques.

Bellow this are all the implementations for the different nodes. Followed by the match_token_to_node function which takes in a token and returns the corrent ast node in order to translate tokens into usable sequences.

At the top of the file there is also a two helper functions to translate to and from my custom base type implementation which will be discussed later


