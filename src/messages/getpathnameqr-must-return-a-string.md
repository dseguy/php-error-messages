# getPathname() must return a string

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/getpathnameqr-must-return-a-string.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/getpathnameqr-must-return-a-string.html","name":"getPathname() must return a string","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T11:30:16+00:00","dateModified":"2026-11-26T11:30:16+00:00","description":"When ``Phar::buildFromIterator()`` walks a set of files, it takes the path of each entry from its ``getPathname()`` method","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/getpathnameqr-must-return-a-string.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
When `Phar::buildFromIterator()` walks a set of files, it takes the path of each entry from its `getPathname()` method. If a class that extends `SplFileInfo` (or one of its subclasses, such as `GlobIterator`) overrides `getPathname()` and returns something other than a string, Phar cannot use the path and throws this exception.

The check applies only to user-defined classes that override the method. The exception is an `UnexpectedValueException`, and the archive is not built.

## Example

```php
<?php

class MyGlobIterator extends GlobIterator {
    public function getPathname(): int {
        return 1;
    }
}

class MyIterator extends RecursiveDirectoryIterator {
    public function current(): SplFileInfo {
        return new MyGlobIterator(parent::current()->getPath() . '/*');
    }
}

$phar = new Phar('test.phar');
$phar->startBuffering();
$phar->buildFromIterator(
    new RecursiveIteratorIterator(
        new MyIterator('content', FilesystemIterator::SKIP_DOTS)
    ),
    __DIR__
);

?>
```

## Literal Examples
+ UnexpectedValueException: getPathname() must return a string

## Alternatives
+ Make ``getPathname()`` return the path as a string, and do not override it if the default behaviour is enough.
+ Wrap the call in a try/catch around ``buildFromIterator()`` if the iterator comes from an external source.

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()