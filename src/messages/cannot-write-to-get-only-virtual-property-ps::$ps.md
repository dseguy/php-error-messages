# Cannot write to get-only virtual property %s::$%s

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-write-to-get-only-virtual-property-ps::$ps.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-write-to-get-only-virtual-property-ps::$ps.html","name":"Cannot write to get-only virtual property %s::$%s","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T17:31:06+01:00","dateModified":"2026-11-26T17:31:06+01:00","description":"A virtual property is a property declared with property hooks but without a backing value: its value is computed by the ``get`` hook and stored nowhere","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-write-to-get-only-virtual-property-ps::$ps.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
A virtual property is a property declared with property hooks but without a backing value: its value is computed by the `get` hook and stored nowhere. If the class only declares a `get` hook, the property is read-only, and assigning to it throws this error.

The message names the class and the property, for example `Cannot write to get-only virtual property Temperature::$celsius`. It is an `Error`, so an uncaught assignment is a fatal error. To make the property writable, declare a `set` hook as well.

## Example

```php
<?php

class Temperature {
    public int $celsius {
        get => 20;
    }
}

$t = new Temperature();
$t->celsius = 25;

?>
```

## Literal Examples
+ Cannot write to get-only virtual property Temperature::$celsius

## Alternatives
+ Only read the property, and compute its value in the ``get`` hook.
+ Add a ``set`` hook to the property, so that assignments are handled by the class.

## Related error messages
+ [cannot-modify-readonly-property-%s::$%s](cannot-modify-readonly-property-%s::$%s.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()