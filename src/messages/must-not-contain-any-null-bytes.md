# must not contain any null bytes

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/must-not-contain-any-null-bytes.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/must-not-contain-any-null-bytes.html","name":"must not contain any null bytes","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T17:31:06+01:00","dateModified":"2026-11-26T17:31:06+01:00","description":"This error is raised when a string argument contains a null byte (``\\0``, ASCII 0)","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/must-not-contain-any-null-bytes.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised when a string argument contains a null byte (`\0`, ASCII 0). Many PHP functions use C strings internally, where a null byte marks the end of the string, so PHP refuses such values instead of silently truncating them. This is common with file paths, where a null byte could be used to make a check see one filename while the filesystem opens another.

Since PHP 8.0, the function throws a `ValueError` naming the offending argument, for example `file_get_contents(): Argument #1 ($filename) must not contain any null bytes`. If the exception is not caught, it is a fatal error.

The most frequent sources are user input (form fields, query strings, uploaded file names) and data read from binary files, where a null byte is perfectly valid but is not valid in a path or in a function argument expecting text.

## Example

```php
<?php

file_get_contents("config\0.ini");

?>
```

## Literal Examples
+ file_get_contents(): Argument #1 ($filename) must not contain any null bytes
+ file_exists(): Argument #1 ($filename) must not contain any null bytes

## Alternatives
+ Check the value before using it, with strpos($value, "\0") !== false, and reject or clean the input.
+ Remove the null bytes with str_replace("\0", "", $value) when it is safe to do so for your data.
+ Catch the ``ValueError`` if the value comes from an untrusted source and the error must be handled gracefully.

## Related error messages
+ [argument-#%d-must-be-greater-than-or-equal-to-0](argument-#%d-must-be-greater-than-or-equal-to-0.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[Since PHP 8.0, functions that receive a string containing a null byte throw a ValueError instead of emitting a warning or returning false.](Since PHP 8.0, functions that receive a string containing a null byte throw a ValueError instead of emitting a warning or returning false.)