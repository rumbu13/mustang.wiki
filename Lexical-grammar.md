# Projects
Each Mustang project can consist of one or more source files, known as translation units. Mustang compiler interprets source files as a sequence of Unicode characters supporting various encoding schemes. The prefered format for Mustang source code is UTF-8.

# Source conformance
Each translation unit is converted to UTF-8 before any processing and is padded with at least one '\0' character at the end, if necessary. The compiler will expect this '\0' character as the end of file.

# Lexical analysis
Since Mustang doesn't include any preprocessing mechanism, the source code is analyzed including the code sections which are not meant to be compiled due to conditional ccompilation instructions.

```antlr
source_code
  : lexical_entity*
  ;

lexical_entity
  : whitespace
  | comment
  | token

whitespace
  : U+0009
  | U+000B
  | U+000C
  | UnicodeClass Zs
  | newline

newline
  : U+000D
  | U+000A
  | U+0085
  | U+2028
  | U+2029

```
