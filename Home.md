# Naming
* Good Old Times: No variable names, no functions, limited memory.
* Go Forth: Stack Machine
* Monolith: No abstractions
* Cookbook: Procedural
* Pipeline: Functional / Pipeline
* Code Golf: Shortest LoC
* Infinite Mirror: Recursion
* Kick Forward: Continuation-passing
* The One: Monadic Identity / Imperative Functional (The wrapper of all things)
* Things: Objects
* Letterbox: Messaging
* Closed Maps: Prototype
* Abstract Things: Abstract Data Types
* Hollywood: Callback Hell / Inversion of Control
* Bulletin Board: Publisher/Subscriber
* Introspective: Introspective
* Aspects: Aspect-Oriented
* Plugins: Dynamically Loadable Modules
* Constructivist: Constructive / Fallback to meaningful defaults
* Tantrum: Design by contract
* Passive Aggressive: Exceptions
* Declared Intentions: Type Checking (in run-time)
* Quarantine: Monadic IO, lazy evaluation
* Persistent Tables: Relational Database
* Spreadsheet: Spreadsheet, active data
* Lazy rivers: generators, data stream
* Actors: multi-thread messaging
* Dataspaces: multi-thread shared memory, data intensive parallelism
* Map-Reduce
* Double Map-Reduce: Hadoop
* .
* Trinity: Model-View-Controller
* RESTful

# References
* [Exercises in Programming Style \| Henrik Warne's blog](https://henrikwarne.com/2018/03/13/exercises-in-programming-style/)
* [sajjadt/programming\-styles: Term frequency implementation in different programming styles](https://github.com/sajjadt/programming-styles)

# Exercise 08 - Kick Forward

Other names:
* Continuation-passing style
* Crochet loop

First tried to place functions at module-level and call them from main function.

```
function read_file(string $filepath, (function(mixed, mixed): void) $func): void {
  $text = \file_get_contents($filepath);
  $func($text, filter_chars);
}

function filter_chars(string $text, (function(mixed, mixed): void) $func): void {
  $pattern = re"/[\W_]+/";
  $replaced = Regex\replace($text, $pattern, ' ');
  $func($replaced, normalize);
}

...

function main(): void {
  read_file($filepath, filter_chars);
}
```

* this didn't work, because can't refer functions this way. 
* tried to be smart and wrap functions in lambda expressions

```
function main(): void {
  read_file($filepath, $x ==> filter_chars($x));
}
```

* But this won't work because filter_chars takes two arguments, the second being the next function in callback chain.
* which will result in putting the whole chain in the main function instead of locally determining next function in the previous function.
* I need to refer to the functions just using their names, without dealing with arguments.
* Hence went with the solution of putting all functions into a class and make them static. Now I can refer them via `HH\class_meth(Functions::class, 'FUNC_NAME')`.

When declaring functions I chose to make the type of every second argument `(function(mixed, mixed): void) $func`. 

* I could have used the first argument to indicate the type of the input and get rid of the `mixed`.
* However, there is no way of getting rid of the second `mixed`. Any attempt to reduce the type to a function will end up needing to putting the types of the whole callback chain there. Hence went with symmetry, since we already had given up on well typing in this style.
* Though $func has to be `(function(): void)` and can't be `mixed`. Otherwise can't call `$func()` in the body.


---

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
