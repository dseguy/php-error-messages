# %s(): cURL option CURLOPT_%s must not contain any null bytes

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/psqr:-curl-option-curlopt_ps-must-not-contain-any-null-bytes.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/psqr:-curl-option-curlopt_ps-must-not-contain-any-null-bytes.html","name":"%s(): cURL option CURLOPT_%s must not contain any null bytes","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-11-26T09:59:55+00:00","dateModified":"2026-11-26T09:59:55+00:00","description":"This error is raised by ``curl_setopt()`` and ``curl_setopt_array()`` when a string value given to a cURL option contains a null byte","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/psqr:-curl-option-curlopt_ps-must-not-contain-any-null-bytes.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
This error is raised by `curl_setopt()` and `curl_setopt_array()` when a string value given to a cURL option contains a null byte. The cURL library reads these strings as C strings, so a null byte would silently cut the value short: a URL, a header or a cookie could end up different from what the code wrote. PHP refuses the value instead.

The message names the option that was rejected, for example `CURLOPT_URL`, `CURLOPT_CUSTOMREQUEST`, `CURLOPT_COOKIE` or `CURLOPT_USERPWD`. Since PHP 8.0 it is a `ValueError`, so an uncaught call is a fatal error.

## Example

```php
<?php

$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "http://example.com/a\0b");

?>
```

## Literal Examples
+ curl_setopt(): cURL option CURLOPT_URL must not contain any null bytes
+ curl_setopt(): cURL option CURLOPT_COOKIE must not contain any null bytes
+ curl_setopt_array(): cURL option CURLOPT_URL must not contain any null bytes

## Alternatives
+ Check the value before passing it to curl_setopt(), with strpos($value, "\0") !== false, and reject it.
+ Build URLs, headers and cookies from validated data only, for example by encoding user input with rawurlencode() before putting it in the URL.

## Related error messages
+ [must-not-contain-any-null-bytes](must-not-contain-any-null-bytes.html)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()