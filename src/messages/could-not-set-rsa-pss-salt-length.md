# Could not set RSA-PSS salt length

<script type="application/ld+json">{"@context":"https:\/\/schema.org","@graph":[{"@type":"WebPage","@id":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/could-not-set-rsa-pss-salt-length.html","url":"https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/could-not-set-rsa-pss-salt-length.html","name":"Could not set RSA-PSS salt length","isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"2026-10-09T19:30:45+02:00","dateModified":"2026-10-09T19:30:45+02:00","description":"RSA-PSS is a padding scheme for RSA signatures","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-errors.readthedocs.io\/en\/latest\/messages\/could-not-set-rsa-pss-salt-length.html"]}]},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"}]}</script>
## Description
RSA-PSS is a padding scheme for RSA signatures. It uses a random salt, whose length is set by the signing or verifying code. This error is raised when the requested salt length cannot be applied to the RSA key.

The salt must fit alongside the hash inside the RSA modulus, so a key that is too small for the requested salt length cannot use it. The error is most likely with small keys, or with a salt length that is larger than the hash allows.

## Example

```php

```

## Alternatives
+ Use an RSA key of at least 2048 bits.
+ Set the salt length to the length of the digest, which is the most widely supported choice.
+ Check the library or code that sets the salt length, since that is where the requested value comes from.

## Related error messages
+ [openssl_sign](https://www.php.net/manual/en/function.openssl-sign.php)

# Changed Behavior
This error may appear following an evolution in behavior, in previous versions. See 
[]()