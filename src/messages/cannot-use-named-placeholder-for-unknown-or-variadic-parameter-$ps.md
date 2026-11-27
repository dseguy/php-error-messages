# Cannot use named placeholder for unknown or variadic parameter $%s

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-use-named-placeholder-for-unknown-or-variadic-parameter-$ps.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-use-named-placeholder-for-unknown-or-variadic-parameter-$ps.html","name":"Cannot use named placeholder for unknown or variadic parameter $%s","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:42:20+00:00","dateModified":"2026-11-27T17:42:20+00:00","description":"Partial function application lets a call leave some arguments open with the placeholder ``","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-use-named-placeholder-for-unknown-or-variadic-parameter-$ps.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
Partial function application lets a call leave some arguments open with the placeholder `?`, which produces a new callable. A named placeholder, such as `f(b: ?)`, leaves the parameter with that name open.

The name must match a declared parameter that can be filled by name. The error is raised when the name matches no parameter, or when it matches the variadic parameter (`...$c`), which collects extra arguments and cannot be filled one by one. The message names the parameter, for example `$c`.

For an unknown name on a function without a variadic parameter, PHP reports `Unknown named parameter` instead.

## Example

```php
<?php

function f(...$c) {}

$partial = f(c: ?);

?>
```

## Literal Examples
+ Cannot use named placeholder for unknown or variadic parameter $c

## Alternatives
+ Use a placeholder only for a declared, non-variadic parameter, and check the name against the function signature.
+ Pass the variadic values as positional arguments after the placeholders, or leave them out of the partial call.

## Related error messages
+ [named-parameter-$%s-overwrites-previous-%s](named-parameter-$%s-overwrites-previous-%s.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()