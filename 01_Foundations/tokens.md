TOKEN:-

A token is the basic unit of text that a language model processes

It is NOT exactly a word.

Examples:-
"Hello world"
MIGHT BECOME=["Hello","world"]
"unbelievable"
MIGHT BECOME=["un","believ","able"]

# Tokens are a pieces of text,not necessarily full words

>Context window-> number of tokens the model can progress

EXAMPLE: If model has 8,000 token limit, INPUT+OUTPUT together must be less than or equal to 8,000 tokens.

If you exceed it:Old context gets cut off.


Why don’t models use words instead of tokens?
Because:
It handles rare words better
It handles new words better
It handles multiple languages
It reduces vocabulary size
This technique is called:
Subword tokenization