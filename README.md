# @lezer/php

This is Exercism's fork of `@lezer/php`, published as
`@exercism/lezer-php`. Our changes live on the `exercism` branch:

- `from` can be used as a function or method name.
- `foreach ($xs as &$x)` and `foreach ($xs as $k => &$x)` parse.
- `class` and `static` are case-insensitive, like every other keyword.

This is a PHP grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in part on the corresponding [tree-sitter
grammar](https://github.com/tree-sitter/tree-sitter-php) and the [Zend
Yacc
grammar](https://github.com/php/php-src/src/branch/main/Zend/zend_language_parser.y).

The code is licensed under an MIT license.
