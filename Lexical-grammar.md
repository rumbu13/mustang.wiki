# Translation Units
A Mustang project can consist of one or more source files, known as translation units. Mustang compiler interprets source files as a sequence of Unicode characters supporting various encoding schemes but the preferred format for Mustang source code is UTF-8. There is no separation of context between source files, all being compiled as a single library or executable.

# Lexical analysis
Since Mustang doesn't include any preprocessing mechanism, the source code is analyzed including the code sections which are not meant to be compiled due to conditional compilations instructions.

```antlr
source_code
  : lexical_entity*
  ;

lexical_entity
  : whitespace
  | comment
  | token
  ;

whitespace
  : U+0009
  | U+000B
  | U+000C
  | UnicodeClass Zs
  | newline
  ;

newline
  : U+000D
  | U+000A
  | U+0085
  | U+2028
  | U+2029
  ;

comment
  : regular_comment
  | documentation
  ;

regular_comment
  : line_comment
  | block_comment
  ;

```
