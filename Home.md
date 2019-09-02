Diary

# 2019-08-29
I tried to convert all global variables in Monolithic example from value semantics vec, dict to reference semantics Vector, Map. It was only 2/3 successful.

- [HHVM 3\.25\.0, 3\.24\.4, and 3\.21\.8 \| HHVM](https://hhvm.com/blog/2018/03/15/hhvm-3.25.html) inout parameters
- [Ending PHP Support, and The Future Of Hack \| HHVM](https://hhvm.com/blog/2018/09/12/end-of-php-support-future-of-hack.html)
- [PHP: Sorting Arrays \- Manual](https://www.php.net/manual/en/array.sorting.php)
- [Getting WordPress running on HHVM \| HHVM](https://hhvm.com/blog/3095/getting-wordpress-running-on-hhvm) `could not allocate XXX bytes for translation cache` error. -> Had to `kill -9` hhvm servers that were running.

# 2019-09-01

I think I finally figured out CLI setup in Hack.

```
php composer.phar require hhvm/hsl hhvm/hhvm-autoload facebook/hh-clilib
php composer.phar require --dev hhvm/hhast:4.15.5
```
