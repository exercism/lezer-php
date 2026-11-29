# @lezer/php

## Exercism's fork

This is Exercism's fork of [@lezer/php](https://code.haverbeke.berlin/lezer/php).
Exercism uses it, through `@exercism/codemirror-lang-php`, to parse the code in the PHP editor on [exercism.org](https://exercism.org).
It is published on npm as `@exercism/lezer-php`.
Our changes are on the `exercism` branch, and the `main` branch follows upstream.
Below this section, the README is upstream's.

The fork parses these, which upstream reports as errors:

- `from` used as a function or method name.
- `foreach ($xs as &$x)` and `foreach ($xs as $k => &$x)`.
- `class` and `static` in any case, like every other keyword.

### Install and use

To install it, run:

```
npm install @exercism/lezer-php
```

The package exports a Lezer `parser`. To use the parser in CodeMirror, install `@exercism/codemirror-lang-php`, which wraps the parser. To parse code directly:

```javascript
import {parser} from "@exercism/lezer-php"

const tree = parser.parse("<?php echo 1;")
```

### Building and testing

To build and test it from a checkout, run `npm install` (which also builds the parser), then `npm test`.

### Contributing

Contributions to this fork follow the Exercism [Code of Conduct](https://exercism.org/docs/using/legal/code-of-conduct).
Please read about how to [contribute to Exercism](https://exercism.org/docs/building).

---

This is a PHP grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in part on the corresponding [tree-sitter
grammar](https://github.com/tree-sitter/tree-sitter-php) and the [Zend
Yacc
grammar](https://github.com/php/php-src/src/branch/main/Zend/zend_language_parser.y).

The code is licensed under an MIT license.
