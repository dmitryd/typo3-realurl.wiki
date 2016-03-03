## FAQ

* [How do I set 'L' to the default language value without using it in the URL?](#how-do-i-set-l-to-the-default-language-value-without-using-it-in-the-url)
* [My record titles are not unique. How do I use them in aliases?](#my-record-titles-are-not-unique-how-do-i-use-them-in-aliases)
* [My URLs still look like /index.php?id=12345. What's the problem?](#my-urls-still-look-like-indexphpid12345-whats-the-problem)
* [My URLs look like /46/. What's the problem?](#my-urls-look-like-46-whats-the-problem)
* [RealURL does not work!](#realurl-does-not-work)
* [I found a bug...](#i-found-a-bug)


## How do I set 'L' to the default language value without using it in the URL?
You should use both RealURL and TypoScript for that. RealURL configuration will look like:

```php
array(
	'GETvar' => 'L',
	'valueMap' => array(
		'fr' => 1,
		'it' => 2,
	),
	'noMatch' => 'bypass',
),
```

TypoScript will look like:

```
config {
	language = de
	sys_language_uid = 0
}

[globalVar = GP:L = 1]
config {
	language = fr
	sys_language_uid = 1
}
[globalVar = GP:L = 2]
config {
	language = it
	sys_language_uid = 2
}
[global]
```

## My record titles are not unique. How do I use them in aliases?
RealURL appends numbers in such cases. However if you clear caches, URLs may change because numbers are appended on "first come – first served" basis. If you want to ensure unique URLs, use uid as a part of the alias:

```php
array(
	'GETvar' => 'tx_myext_plugin[uid]',
	'lookUpMap' => array(
		...
		'alias_field' => 'CONCAT(title, '-', uid),
		...
	)
)
```

## My URLs still look like /index.php?id=12345. What's the problem?

You forgot to enable RealURl in TypoScript using

```
config.tx_realurl_enable = 1
```

## My URLs look like /46/. What's the problem?

This does not happen with RealURL 2.x anymore. Upgrade from version 1.x to 2.x.

## RealURL does not work!

It does. Please, check you configuration and ask questions in TYPO3 mailing lists.

## I found a bug...

I can add very little to [this classic writing](http://catb.org/~esr/faqs/smart-questions.html#idp42167136)...

The first thing you do is you ask in the TYPO3 mailing lists. If nobody else has this problem, than you have to double check that you do everything correctly (configuration, root page flags, database up to date, etc). Only than you write it in [the bug tracker](https://github.com/dmitryd/typo3-realurl/issues) and put as many details as you can.