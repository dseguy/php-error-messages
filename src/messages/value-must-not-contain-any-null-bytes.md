# Value must not contain any null bytes

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/value-must-not-contain-any-null-bytes.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/value-must-not-contain-any-null-bytes.html","name":"Value must not contain any null bytes","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T17:31:06+01:00","dateModified":"2026-11-26T17:31:06+01:00","description":"This error is raised when the ``value`` of a ``DOMTokenList`` (the ``classList`` of an element) is set to a string that contains a null byte","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/value-must-not-contain-any-null-bytes.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised when the `value` of a `DOMTokenList` (the `classList` of an element) is set to a string that contains a null byte. The value is written to the `class` attribute of the element, and a null byte would end that attribute early in the underlying C library. PHP refuses the value instead, and the attribute is left unchanged.

The message is a `ValueError`. Since it is thrown from a property write, an uncaught error stops the script.

## Example

```php
<?php

$dom = DOM\XMLDocument::createFromString('<root/>');
$dom->documentElement->classList->value = "\0";

?>
```

## Literal Examples
+ ValueError: Value must not contain any null bytes

## Alternatives
+ Check the string before assigning it to the ``value`` property, with strpos($value, "\0") !== false, and reject it.
+ Build the class list from a fixed list of class names, never from raw user input.

## Related error messages
+ [must-not-contain-any-null-bytes](must-not-contain-any-null-bytes.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()