* [Cache](#cache)
  * [Why don't you use caching framework?](#why-dont-you-use-caching-framework)
  * [I still want to use my own cache implementation. How can I do that?](#i-still-want-to-use-my-own-cache-implementation-how-can-i-do-that)
* [Miscellaneous](#miscellaneous)
  * [What happened to Forge?](#what-happened-to-forge)
  * [I reported a bug at Forge. Will you look at it?](#i-reported-a-bug-at-forge-will-you-look-at-it)
  * [I do not like your answers. They are rude.](#i-do-not-like-your-answers-they-are-rude)

## Cache

### Why don't you use caching framework?

Caching framework is a great TYPO3 feature but it does not fully meet requirements for the RealURL cache. RealURL uses the following types of caches:
* URL cache. Unlike version 1.x, version 2.x uses a single cache for encoding and decoding. When encoding, it needs to fetch a cache entry using original URL as a key. When decoding, it needs to fetch a cache entry using speaking URL.
* Path cache. When encoding, RealURL needs to fetch the entry using language and page id with no (zero)  expiration time. When decoding, it needs to fetch a cache entry using root page id and segments of the path with longest expiration time.
* Alias cache uses multiple conditions when decoding and encoding.

From the cache requirements it is clear that using a single cache key it is not possible to meet those requirements. Theoretically it is possible by using tags but that would make extra overhead: currently there is a single optimized query for each cache operation while with caching framework it will take several database operations. When using non-database caches, certain systems (like memcached) do not guarantee that tags and data will both present. Thus cache can be corrupted.

### I still want to use my own cache implementation. How can I do that?

You can implement an interface named \DmitryDulepov\Realurl\Cache\CacheInterface in your own class and configure cache in the RealURL configuration. Note that you will loose Backend modules. You'll have to make your own cache management in the Backend.

I know that changing interfaces is bad. I will try hard not to change them unless it is not possible to fix a bug without changing the interface. If inetrfaces change, I will announce it.

## Miscellaneous

### What happened to Forge?

RealURL is now developed at GitHub because GitHub is faster and allows better collaboration. Forge project is no longer active.

### I reported a bug at Forge. Will you look at it?

No. Forge issues were for RealURL 1.x. That version is no longer maintained or supported. Use version 2.x and [submit issues to GitHub project](https://github.com/dmitryd/typo3-realurl/issues).

### I do not like your answers. They are rude.

They are not rude :) This is called cultural differences. I simply like to be precise and exact. Therefore I lack those usual "how do you do?", etc. I am happy to communicate to you and discuss things with you as long as we both stay on the subject without switching to offtopic questions.

Yes, I can say plain straight "no" instead of saying "I do not think it will be a good idea" but I always clearly explain my decisions and I want to be honest with you. This is not rude.

Thanks for understanding!
