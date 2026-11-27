# Session id must be of type string, %s given

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/session-id-must-be-of-type-string,-ps-given.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/session-id-must-be-of-type-string,-ps-given.html","name":"Session id must be of type string, %s given","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-27T17:42:22+00:00","dateModified":"2026-11-27T17:42:22+00:00","description":"When a session save handler implements ``SessionIdInterface``, PHP calls its ``create_sid()`` method to make a new session ID","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/session-id-must-be-of-type-string,-ps-given.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
When a session save handler implements `SessionIdInterface`, PHP calls its `create_sid()` method to make a new session ID. The method must return a string. If it returns another type, such as `false`, `null` or an integer, PHP throws this `TypeError`, and the session does not start.

The `%s` is the type that was returned, for example `bool` for `false`. The check runs in `session_start()` and in `session_create_id()`.

## Example

```php
<?php

class MySession extends SessionHandler implements SessionIdInterface {
    #[ReturnTypeWillChange]
    public function create_sid() {
        return false;
    }
}

session_set_save_handler(new MySession(), true);
session_start();

?>
```

## Literal Examples
+ Session id must be of type string, bool given

## Alternatives
+ Return a string from ``create_sid()``, for example a random hex string made with ``bin2hex(random_bytes(16))``.
+ Remove ``SessionIdInterface`` from the handler if the default session ID generation is enough.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()