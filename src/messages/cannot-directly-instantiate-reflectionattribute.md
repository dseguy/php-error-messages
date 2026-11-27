# Cannot directly instantiate ReflectionAttribute

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-instantiate-reflectionattribute.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-instantiate-reflectionattribute.html","name":"Cannot directly instantiate ReflectionAttribute","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:58:53+00:00","dateModified":"2026-11-27T17:58:53+00:00","description":"``ReflectionAttribute`` describes an attribute attached to a class, method, property, function or parameter","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-instantiate-reflectionattribute.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
`ReflectionAttribute` describes an attribute attached to a class, method, property, function or parameter. Instances are not created by hand: they are returned by the `getAttributes()` method of the reflector that holds the attribute, such as `ReflectionClass::getAttributes()`.

In practice, `new ReflectionAttribute()` from user code first fails with `Call to private ReflectionAttribute::__construct() from global scope`, because the constructor is private. The message in this entry is the `ReflectionException` thrown by the constructor if it is ever reached.

## Example

```php
<?php

#[Attribute]
class Route {}

#[Route]
class Controller {}

$attribute = new ReflectionAttribute();

?>
```

## Literal Examples
+ Cannot directly instantiate ReflectionAttribute

## Alternatives
+ Get the attributes from a reflector, for example ``(new ReflectionClass(Controller::class))->getAttributes()``, and use the objects it returns.
+ Use ``getName()`` and ``getArguments()`` on the returned objects to read the attribute, and ``newInstance()`` to create the attribute class.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()