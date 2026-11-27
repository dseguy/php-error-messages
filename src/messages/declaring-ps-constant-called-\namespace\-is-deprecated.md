# Declaring %s constant called 'namespace' is deprecated

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/declaring-ps-constant-called-\\namespace\\-is-deprecated.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/declaring-ps-constant-called-\\namespace\\-is-deprecated.html","name":"Declaring %s constant called 'namespace' is deprecated","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T17:31:06+01:00","dateModified":"2026-11-26T17:31:06+01:00","description":"``namespace`` is a reserved word in PHP, because it introduces the namespace keyword used to declare namespaces","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/declaring-ps-constant-called-\\namespace\\-is-deprecated.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
`namespace` is a reserved word in PHP, because it introduces the namespace keyword used to declare namespaces. Using it as the name of a class, interface, trait or enum constant is now deprecated, since the name may be reserved for future use in the language.

The message names the kind of declaration that holds the constant: `class`, `interface`, `trait` or `enum`. The name is case-insensitive, so `NAMESPACE`, `Namespace` and `namespace` all trigger it. The constant still works in PHP 8.6, but the code should be changed before a future version removes it.

## Example

```php
<?php

class Foo {
    const NAMESPACE = 'class constant value';
}

?>
```

## Literal Examples
+ Deprecated: Declaring class constant called 'namespace' is deprecated
+ Deprecated: Declaring interface constant called 'namespace' is deprecated
+ Deprecated: Declaring trait constant called 'namespace' is deprecated
+ Deprecated: Declaring enum constant called 'namespace' is deprecated

## Alternatives
+ Rename the constant, for example to ``NAMESPACE_NAME`` or ``NS``.
+ Keep the global ``define('namespace', ...)`` out of the code: the same name can be a problem for global constants too.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[Since PHP 8.6, declaring a class constant named namespace emits a deprecation notice.](Since PHP 8.6, declaring a class constant named namespace emits a deprecation notice.)