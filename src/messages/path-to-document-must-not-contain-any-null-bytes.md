# Path to document must not contain any null bytes

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/path-to-document-must-not-contain-any-null-bytes.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/path-to-document-must-not-contain-any-null-bytes.html","name":"Path to document must not contain any null bytes","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-25T20:03:12+00:00","dateModified":"2026-11-25T20:03:12+00:00","description":"This error is raised when the path of a document to load contains a null byte","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/path-to-document-must-not-contain-any-null-bytes.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised when the path of a document to load contains a null byte. The file is opened by the operating system through a C string, so a null byte would cut the path short and the wrong file could be read. PHP refuses the path instead.

The message is a `ValueError` naming the argument, for example `Dom\XMLDocument::createFromFile(): Argument #1 ($path) must not contain any null bytes`. It is raised by the new DOM API's file loaders, such as `Dom\XMLDocument::createFromFile()` and `Dom\HTMLDocument::createFromFile()`, and it is not caught unless the code does so.

## Example

```php
<?php

$dom = Dom\XMLDocument::createFromFile("document\0.xml");

?>
```

## Literal Examples
+ Dom\XMLDocument::createFromFile(): Argument #1 ($path) must not contain any null bytes
+ Dom\HTMLDocument::createFromFile(): Argument #1 ($path) must not contain any null bytes

## Alternatives
+ Check the path before loading the document, with strpos($path, "\0") !== false, and reject it.
+ Build the path from a fixed directory and a validated file name, never from raw user input.

## Related error messages
+ [must-not-contain-any-null-bytes](must-not-contain-any-null-bytes.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()