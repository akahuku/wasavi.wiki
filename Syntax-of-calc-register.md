## Syntax

```
expression := addive-expression

addive-expression := multiply-expression + multiply-expression
                     multiply-expression - multiply-expression

multiply-expression := factor * factor
                    := factor / factor
                    := factor % factor

factor := ( expression )
          0[xX][a-fA-F]+
          0[bB][01_]+
          0[0-7]+
          (0|[1-9][0-9]*)\.[0-9]*([eE][+-]?[0-9]+)?
          \.[0-9]*([eE][+-]?[0-9]+)?
          (0|[1-9][0-9]*)([eE][+-]?[0-9]+)?
```