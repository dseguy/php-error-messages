# Cannot directly construct Watcher, use Context::add

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-watcher,-use-context::add.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-watcher,-use-context::add.html","name":"Cannot directly construct Watcher, use Context::add","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:42:17+00:00","dateModified":"2026-11-27T17:42:17+00:00","description":"``Io\\Poll\\Watcher`` is the object that tells a polling context when a handle is ready for the events you asked for","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/cannot-directly-construct-watcher,-use-context::add.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
`Io\Poll\Watcher` is the object that tells a polling context when a handle is ready for the events you asked for. A watcher belongs to the context that created it, so it is not built with `new`: it is returned by `Io\Poll\Context::add()`.

In practice, `new Io\Poll\Watcher()` from user code first fails with `Call to private Io\Poll\Watcher::__construct() from global scope`, because the constructor is private. The message in this entry is the internal guard that the constructor runs if it is ever called.

## Example

```php
<?php

$watcher = new Io\Poll\Watcher();

?>
```

## Literal Examples
+ Cannot directly construct Watcher, use Context::add

## Alternatives
+ Create the context with ``new Io\Poll\Context()``, then call ``add()`` on it to get a watcher for a handle.
+ Keep the watcher returned by ``add()`` and use it to change or remove the events for that handle.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()