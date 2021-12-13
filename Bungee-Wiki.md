Bungee uses a `Cord` class with the following methods for manipulating strings:

## capitalise()

Capitalises the first letter of the first word in the string. Option to capitalise the first letter of all words in the string.

`$all` is a boolean value, defaults to false. If capitalisation of all words in the string is required, set `$all` to true.

```php
capitalise($string, $all)

// Example capitalising first letter of first word only

capitalise('a sentence needs to start with a capital.'); // --> 'A sentence needs to start with a capital.'

// Example capitalising first letter of all words

capitalise('dr joe bloggs', true); // --> 'Dr Joe Bloggs'
```


## getOuttaHere()

Removes all instances of a character or a substring or removes a specific character or substring from a given string. 

`$removeMe` takes either a character (all instances will be removed), a substring (all instances will be removed) or an integer, where the integer is the position of the character in the string. 

If removal of a specific range of characters is required, the `$upperLimitOption` should be an integer that denotes the position of the final character to be removed.

```php
getOuttaHere($string, $removeMe, $upperLimitOption)

// Example removing specific character

getOuttaHere('The quick brown fox', 5); // --> 'The uick brown fox'

// Example removing all instances of a character

getOuttaHere('The quick brown fox', 'o'); // --> 'The quick brwn fx'

// Example removing a specific substring

getOuttaHere('The quick, quick brown fox', 5, 11); // --> 'The quick brown fox'

// Example removing all instances of a substring

getOuttaHere('The quick brown fox jumps and the slow red fox jumps', ' jumps'); // --> 'The quick brown fox and the slow red fox'

```


## goHalves()

Splits a string into two array items at a given character position, option to remove the character where the strings are split.

`$separator` is optional and should be an integer value, `$removeCharacterOption` should be a boolean `(default = false)`.

If the string is to be split evenly (or in the event of an odd number of characters, with one more character in the final string), then leave out the options.

```php
goHalves($string, $separator, $removeCharacterOption)


// Example with options

goHalves('Hello World!', 6, true); // --> ['Hello', 'World']

// Example without options

goHalves('abcdefghijk'); // --> ['abcde', 'fghijk']
```


## joinUp()

Concatenates two strings

```php
joinUp($str1, $str2);

joinUp('Hello', ' World'); // --> Hello World
```


## shout()

Make string all uppercase.

```php
shout($string)

shout('Hello world'); // --> 'HELLO WORLD'
```


## stickToFront()

Prepends a string onto another string.

```php
stickToFront($string, $stringToPrepend)

stickToFront('World', 'Hello '); // --> 'Hello World'
```


## stickToEnd()

Appends a string onto another string.

```php
stickToEnd($string, $stringToAppend)

stickToEnd('Hello ', 'World'); // --> 'Hello World'
```


## whisper()

Make string all lowercase.

```php
whisper($string)

whisper('Hello world'); // --> 'hello world'
```
