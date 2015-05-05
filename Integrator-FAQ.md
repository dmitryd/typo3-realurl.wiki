# Integrator FAQ

* [How do I set 'L' to the default language value without using it in the URL?](#how-do-i-set-l-to-the-default-language-value-without-using-it-in-the-url)
* [My record titles are not unique. How do I use them in aliases?](#my-record-titles-are-not-unique-how-do-i-use-them-in-aliases)
* [My URLs still look like /index.php?id=12345. What's the problem?](#my-urls-still-look-like-indexphpid12345-whats-the-problem)
* [My URLs look like /46/. What's the problem?](#my-urls-look-like-46-whats-the-problem)
* [RealURL does not work!](#realurl-does-not-work)


## How do I set 'L' to the default language value without using it in the URL?
You should use both RealURl and TypoScript for that. RealURL configuration will look like:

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
