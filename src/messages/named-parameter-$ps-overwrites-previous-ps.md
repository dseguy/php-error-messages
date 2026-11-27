# Named parameter $%s overwrites previous %s

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/named-parameter-$ps-overwrites-previous-ps.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/named-parameter-$ps-overwrites-previous-ps.html","name":"Named parameter $%s overwrites previous %s","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:42:21+00:00","dateModified":"2026-11-27T17:42:21+00:00","description":"A named argument sets a parameter by its name","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/named-parameter-$ps-overwrites-previous-ps.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
A named argument sets a parameter by its name. If the same parameter was already given a value, either by a positional argument earlier in the call or by a placeholder in a partial application, PHP cannot know which value to use, and throws this `Error`.

The second `%s` tells the kind of the earlier value. It is `argument` when a positional argument filled the parameter, as in `str_pad("a", 5, string: "b")`, where `$string` was already set by the first argument. It is `placeholder` when a `?` placeholder was used in a partial application, as in `f(?, a: 2)`. The placeholder form is available since PHP 8.6.

## Example

```php
<?php

str_pad("a", 5, string: "b");

function f($a, $b) {}
f(?, a: 2);

?>
```

## Literal Examples
+ Named parameter $string overwrites previous argument
+ Named parameter $a overwrites previous placeholder

## Alternatives
+ Pass each parameter only once: use either a positional value or a named one, not both.
+ Check the function signature before calling it with named arguments, so that the names used do not overlap with the positional values.

## Related error messages
+ [cannot-use-named-placeholder-for-unknown-or-variadic-parameter-$%s](cannot-use-named-placeholder-for-unknown-or-variadic-parameter-$%s.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()