# key must not contain any null bytes

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/key-must-not-contain-any-null-bytes.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/key-must-not-contain-any-null-bytes.html","name":"key must not contain any null bytes","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T17:31:06+01:00","dateModified":"2026-11-26T17:31:06+01:00","description":"This error is raised by the LDAP functions that take an entry as an associative array, such as ``ldap_add()`` and ``ldap_modify()``, when an attribute name (an array key) contains a null byte","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/key-must-not-contain-any-null-bytes.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised by the LDAP functions that take an entry as an associative array, such as `ldap_add()` and `ldap_modify()`, when an attribute name (an array key) contains a null byte. Attribute names are passed to the LDAP library as C strings, so a null byte would cut the name short and modify a different attribute than the one written in the code. PHP refuses the entry instead.

The message is a `ValueError` that names the argument, for example `ldap_add(): Argument #3 ($entry) key must not contain any null bytes`. Empty attribute names are rejected with a separate message, `key must not be empty`.

## Example

```php
<?php

$ldap = ldap_connect("ldap://localhost");
ldap_add($ldap, "cn=user,dc=example,dc=org", ["cn\0" => "user"]);

?>
```

## Literal Examples
+ ldap_add(): Argument #3 ($entry) key must not contain any null bytes

## Alternatives
+ Check the attribute names before calling the function, with strpos($name, "\0") !== false, and reject them.
+ Build attribute names from a fixed list of known names, never from raw user input.

## Related error messages
+ [must-not-contain-any-null-bytes](must-not-contain-any-null-bytes.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()