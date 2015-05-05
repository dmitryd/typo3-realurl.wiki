# Configuration reference

This page serves as a reference-only. If you do not know how to configure RealURL, visit a "Manual configuration" page to see how to configure the extension.

**Table of contents**
  * [Configuration reference](#configuration-reference)
    * [init section](#init-section)
      * [appendMissingSlash](#appendmissingslash)
      * [emptyUrlReturnValue](#emptyurlreturnvalue)
      * [reapplyAbsRefPrefix](#reapplyabsrefprefix)

## init section

The **init** section contains options that define generic behaviour of RealURL.

### appendMissingSlash
type: boolean/string  
default: ifNotFile,redirect[301]  
If set, the a trailing slash will be added internally to the path if it was not set by the user. For instance someone writes "http://the.site.url/contact" with no slash in the end. "contact" will be interpreted as the filename by RealURL – and the user wanted it to be the directory. So this option fixes that problem. Note that usually such redirection is handled by the Apache web server, so just setting this to `true` does not make much sense.

Keywords are separated by comma. There must be no spaces between keywords. The order of keywords in this directive is not significant.
Notice that this directive processed after the processing hook but before any other directive (even before redirects). Therefore all other directives will see URL with the appended slash if this directive is set. For redirects it means that redirect patterns must have slashes in the end (“/path/”, not just “/path”) to be recognized.

**Keyword: "ifNotFile"**  
You can specify the option as the keyword "ifNotFile". If you use that string as value the slash gets prepended only if the last part of the path doesn't look like a filename (based on the existence of a dot "." character).

**Keyword: "redirect"**  
This keyword will force RealURL to redirect to the location with appended slash. This will ensure that pages do not appear doubled in the Google index (and therefore page rank does not suffer). Notice that it is not the same as redirect action described in the ->actionConfig later in this manual.
The keyword can be optionally followed by the HTTP status code to use for redirect in the square brackets (for example, “redirect[301]”). The following codes are allowed: 301, 302, 303, 307. Redirect will be processed after “ifNotFile”.

### emptyUrlReturnValue
type: string  
default: empty  
If you set this value to a string, that will be the URL returned if the URL is otherwise empty (usually empty URL means home page).

### reapplyAbsRefPrefix
type: boolean  
default: false  
If config.absRefPrefix is set in TypoScript setup, RealURL will strip this prefix before making the final URL. Use this option to reapply the prefix. By default it is not set, so prefix will be lost by default.
If you use linking across domains, do not put full domain name in config.absRefPrefix. Use only “/” as prefix.

## cache section

The **cache** section controls the behavior of RealURL related to the cache.

### banUrlsRegExp
type: string  
default: /tx_solr|tx_indexed_search|(?:^|\?|&)q=/  
This option defines a regular expressions for URLs that should not be cached. Typically those are URLs with unpredictable, free form search strings, like ones from EXT:solr or EXT:indexed_search. The default expression bans URLs from those search engines from polluting the cache.

Note that there is no check for validity of the expression. If the expression is invalid, the cache will behave unpredictably.

### disable
type: boolean  
default: false  
Disabled RealURL cache. This should never be set to `true` in production because of performance reasons.

## fileName section

The **fileName** section defines how RealURL treats the last segment of the URL. It is possible to make the URL look like /path/to/news/item/ or /path/to/news/item.html or have something like rss.xml in the end and to decode it to a certain page type.

