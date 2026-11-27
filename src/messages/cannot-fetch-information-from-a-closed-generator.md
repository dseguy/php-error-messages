# Cannot fetch information from a closed Generator

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-fetch-information-from-a-closed-generator.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-fetch-information-from-a-closed-generator.html","name":"Cannot fetch information from a closed Generator","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:59:26+00:00","dateModified":"2026-11-27T17:59:26+00:00","description":"``ReflectionGenerator`` reads the state of a running generator: the file, the line and the function it is executing","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-fetch-information-from-a-closed-generator.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
`ReflectionGenerator` reads the state of a running generator: the file, the line and the function it is executing. Once the generator has finished, it has no execution state left, so the methods that read it throw this `ReflectionException`.

A generator is closed when it returns, or when it is exhausted by `foreach` as in the example. Methods such as `getExecutingFile()`, `getExecutingLine()` and `getExecutingGenerator()` need a live generator, so call them before the generator finishes.

## Example

```php
<?php

$gen = (function () {
    yield 1;
})();

foreach ($gen as $value) {}

$reflection = new ReflectionGenerator($gen);
$reflection->getExecutingLine();

?>
```

## Literal Examples
+ Cannot fetch information from a closed Generator

## Alternatives
+ Read the generator's information while it is still running, for example from inside the generator body or before the loop ends.
+ Check the state with ``ReflectionGenerator::getExecutingGenerator()`` in a try/catch block if the generator may already be closed.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()