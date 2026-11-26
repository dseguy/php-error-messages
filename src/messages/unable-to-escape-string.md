# Unable to escape string

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/unable-to-escape-string.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/unable-to-escape-string.html","name":"Unable to escape string","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T11:25:21+00:00","dateModified":"2026-11-26T11:25:21+00:00","description":"This error is raised by ``SQLite3::escapeString()`` when the SQLite library cannot allocate the memory it needs to build the escaped copy of the string","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/unable-to-escape-string.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised by `SQLite3::escapeString()` when the SQLite library cannot allocate the memory it needs to build the escaped copy of the string. The method calls `sqlite3_mprintf()` with the `%q` format, which quotes single quotes by doubling them. That call returns a null pointer only when memory is exhausted.

The exception is an `SQLite3Exception`. In normal use, with enough memory, it does not happen, and the escaped string is returned. It is most likely to appear on a server that is already running out of memory, which is a problem to fix at the system level rather than in the code.

## Example

```php
<?php

$escaped = SQLite3::escapeString("O'Reilly");
echo $escaped;

?>
```

## Literal Examples
+ SQLite3Exception: Unable to escape string

## Alternatives
+ Use prepared statements with ``SQLite3::prepare()`` and bound parameters, so that strings are never built into the SQL by hand.
+ Check the memory limit and the load of the server if the error appears regularly.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()