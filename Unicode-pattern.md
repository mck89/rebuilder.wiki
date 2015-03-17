# Unicode pattern
When the "u" modifier is added to the regex it enables the UTF-8 mode. When this mode is active you can use the class `REBuilder\Pattern\UnicodeCharClass` to deal with unicode characters classes. This class can be added using `addUnicodeCharClass` or `addUnicodeCharClassAndContinue` and both this functions accept the unicode character class and the negation flag as parameters. 

For example if you want to match an arabic character you can use:
```php
$regex->addUnicodeCharClass("Arabic");

//or

$regex->addChild(new REBuilder\Pattern\UnicodeCharClass("Arabic"));

echo $regex; // "/\p{Arabic}/"
```

The second argument is a boolean that indicates if the class is negated, this means that the regex will match everything but the characters that belongs to the given unicode class:
```php
$regex->addUnicodeCharClass("N", true); //Match everything but numbers
echo $regex; // "/\P{N}/"
```

You can also use the character "X" to match unicode extended grapheme cluster, this will generate the \X pattern.

You can set or get the character class using `setClass` and `getClass` methods and the negate flag using `setNegate` and `getNegate`.

Note that only valid unicode character classes are accepted, if an invalid character class is supplied an exception is thrown. For a list of valid unicode character classes refer to the [PHP documentation](http://php.net/manual/en/regexp.reference.unicode.php).