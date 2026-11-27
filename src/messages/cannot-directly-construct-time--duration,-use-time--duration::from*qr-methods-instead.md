# Cannot directly construct Time\Duration, use Time\Duration::from*() methods instead

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-time--duration,-use-time--duration::from*qr-methods-instead.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-time--duration,-use-time--duration::from*qr-methods-instead.html","name":"Cannot directly construct Time\\Duration, use Time\\Duration::from*() methods instead","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:42:16+00:00","dateModified":"2026-11-27T17:42:16+00:00","description":"``Time\\Duration`` represents a length of time","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-time--duration,-use-time--duration::from*qr-methods-instead.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
`Time\Duration` represents a length of time. It is not built with `new`: the class offers named factory methods, one per unit, and the constructor only exists to report this error.

In practice, `new Time\Duration()` from user code first fails with `Call to private Time\Duration::__construct() from global scope`, because the constructor is private. The message in this entry is the internal guard that the constructor runs if it is ever called, and PHP code cannot normally reach it.

## Example

```php
<?php

$duration = new Time\Duration(5);

?>
```

## Literal Examples
+ Cannot directly construct Time\Duration, use Time\Duration::from*() methods instead

## Alternatives
+ Create the value with a factory method, such as ``Time\Duration::fromSeconds(5)``, ``Time\Duration::fromMinutes(2)`` or ``Time\Duration::fromIso8601DurationString('PT5S')``.
+ Use the factory method that matches the unit of the number you have, so that no conversion is needed.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()