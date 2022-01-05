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

## upper()

Make string all uppercase.

```php
upper($string)

upper('Hello world'); // --> 'HELLO WORLD'
```

## lower()

Make string all lowercase.

```php
lower($string)

lower('Hello world'); // --> 'hello world'
```

## camel()

Make string camelCase.

```php
camel($string)

camel('Hello world'); // --> 'helloWorld'

camel('hello_world'); // --> 'helloWorld'

camel('hello-world'); // --> 'helloWorld'
```

## kebab()

Make string kebab-case.

```php
kebab($string)

kebab('Hello world'); // --> 'hello-world'

kebab('hello_world'); // --> 'hello-world'

kebab('helloWorld'); // --> 'hello-world'
```

## slug()

Make string slug-friendly.

```php
slug($string)

slug('Hello world'); // --> 'hello-world'

slug('hello_world/'); // --> 'hello-world'

slug('hello@world'); // --> 'hello-at-world'
```


## snake()

Make string snake_case.

```php
snake($string)

snake('Hello world'); // --> 'hello_world'

snake('hello-world'); // --> 'hello_world'

snake('helloWorld'); // --> 'hello_world'
```

## join()

Concatenates two strings

```php
join($str1, $str2);

join('Hello', ' World'); // --> Hello World
```

## prepend()

Prepends a string onto another string. Option to check if string already starts with that string and add it if not by passing `true` as the `$check` parameter (default `false`).

```php
prepend($string, $stringToPrepend, $check)

prepend('World', 'Hello '); // --> 'Hello World'

prepend('/path/to/file/', '/', true); // --> '/path/to/file/'
```

## append()

Appends a string onto another string. Option to check if string already ends with that string and add it if not by passing `true` as the `$check` parameter (default `false`).

```php
append($string, $stringToAppend, $check)

append('Hello ', 'World'); // --> 'Hello World'

append('/path/to/file/', '/', true); // --> '/path/to/file/'
```

## remove()

Removes all instances of a character or a substring or removes a specific character or substring from a given string. 

`$removeMe` takes either a character (all instances will be removed), a substring (all instances will be removed) or an integer, where the integer is the position of the character in the string. 

If removal of a specific range of characters is required, the `$upperLimitOption` should be an integer that denotes the position of the final character to be removed.

```php
remove($string, $removeMe, $upperLimitOption)

// Example removing specific character

remove('The quick brown fox', 5); // --> 'The uick brown fox'

// Example removing all instances of a character

remove('The quick brown fox', 'o'); // --> 'The quick brwn fx'

// Example removing a specific substring

remove('The quick, quick brown fox', 5, 11); // --> 'The quick brown fox'

// Example removing all instances of a substring

remove('The quick brown fox jumps and the slow red fox jumps', ' jumps'); // --> 'The quick brown fox and the slow red fox'

```

## split()

Splits a string into two array items at a given character position, option to remove the character where the strings are split.

`$separator` is optional and should be an integer value, `$removeCharacterOption` should be a boolean `(default = false)`.

If the string is to be split evenly (or in the event of an odd number of characters, with one more character in the final string), then leave out the options.

```php
split($string, $separator, $removeCharacterOption)


// Example with options

split('Hello World!', 6, true); // --> ['Hello', 'World']

// Example without options

split('abcdefghijk'); // --> ['abcde', 'fghijk']
```

## replace()

Replaces an existing character or substring with a given character or substring. This method is case sensitive.
If there is more than one instance of the original substring, all substrings will be replaced by default (eg. example 2)
The `$replacement` parameter can also be an array of strings that will replace the originals in sequential order and ignore any further instances of the original.

```php
replace($string, $original, $replacement)

replace('The quick brown fox jumps over the lazy dog', 'the', 'a'); // --> 'The quick brown fox jumps over a lazy dog'

replace('the quick brown fox jumps over the lazy dog', 'the', 'a'); // --> 'a quick brown fox jumps over a lazy dog'

replace('the quick brown fox jumps over the lazy dog', 'the', ['A', 'one']); // --> 'A quick brown fox jumps over one lazy dog'

replace('I need to buy ?, ? and ?', '?', ['bananas', 'milk']); // --> 'I need to buy bananas, milk and ?'
```

## contains()

Find out if a string contains a character or substring, or multiple characters/substrings.

`$substring` takes either a string or an array of strings. This method returns a boolean and is case sensitive.

`$all` defaults to false but set this option to true if you want to check that all substrings in the array are present. Without this option, the method will return true if at least one of the strings in the `$substrings` array is present.

```php
contains($string, $substring, $all)

contains('Hello world', 'world'); // --> true

contains('hello there world', 'W'); // --> false

contains('hello there world', ['hello', 'donkey']); // --> true

contains('hello there world', ['hello', 'donkey'], true); // --> false
```

## length()

Returns the length of a string as an integer.

```php
length($string)

length('Hello world'); // --> 11
```

## wordCount()

Returns the number of words in the string

```php
wordCount($string)

wordCount('The quick brown fox'); // --> 4
```

## count()

Returns the number of times a given character or substring occurs in a string

```php
count($string, $substring)

count('The quick brown fox', 'o'); // --> 2
```

## excerpt()

Truncates a string at a given limit and adds ... to the end (as in an excerpt).
`$limit` is the number of characters the string should be limited to and the optional `$after` parameter customises the string appended to the end (default ` ...`)

```php
excerpt($string, $limit, $after)

excerpt('Hello world', 5); // --> 'Hello ...'

excerpt('Hello world', 5, '.'); // --> 'Hello.'
```

## wordLimit()

Truncates a string at a given word limit and adds ... to the end (as in an excerpt).
`$limit` is the number of words the string should be limited to and the optional `$after` parameter customises the string appended to the end (default ` ...`)

```php
wordLimit($string, $limit, $after)

wordLimit('The quick brown fox', 2); // --> 'The quick ...'

wordLimit('The quick brown fox', 2, '.'); // --> 'The quick.'
```

## plural()

Returns the plural of a word

```php
plural($string)

plural('child'); // --> 'children'
```

## singular()

Returns the singular of a word

```php
singular($string)

singular('children'); // --> 'child'
```

## urlEncode()

Encodes a query string for a URL

```php
urlEncode($string)

urlEncode('hello-world/?'); // --> 'hello-world%2F%3F'
```

## urlDecode()

Decodes a query string from a URL

```php
urlDecode($string)

urlDecode('hello-world%2F%3F'); // --> 'hello-world/?'
```