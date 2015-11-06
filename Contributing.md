# Contributing guide for Threema Gateway SDK-PHP
Nice to see you want to contribute to this library. :thumbsup: :tada:

## Where to contribute?

As described in [What to know about this fork](What-to-know-about-this-fork) you should push your changes to 
[`community`](https://github.com/rugk/threema-msgapi-sdk-php/tree/community), which is the default branch.
We understand that you may be want to have the changes added to the official Threema SDK hosted at the website. And this is possible, because Threema has expressed that *they will still accept patches* and further changes to their official SDK. If Pull Requests are merged we may periodically reach out to Threema to get these patches into the official SDK.

## Adding a new file

If you add a new PHP file it should always begin like this:
```php
<?php
/**
 * @author Threema GmbH
 * @copyright Copyright (c) 2015 Threema GmbH
 */


```

Even if you are the author of this file you have to write Threema there.
This is only a legal-thing, because it just shows that this file is part of this library and [is licensed](https://github.com/rugk/threema-msgapi-sdk-php/blob/community/LICENSE) under the MIT license.

## Code style

Mostly we keep to the style of the official Threema SDK to keep a persistent style in all parts of the PHP library.

[ToDo: Make a list of all things to pay attention]