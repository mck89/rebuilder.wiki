# Simple patterns

## Char
The class `REBuilder\Pattern\Char` represents a simple text pattern and it can be added using `addChar` or `addCharAndContinue`. This functions accept the string that will be matched in the regex:
```php
$regex->addChar("abc");

//or

$regex->addChild(new REBuilder\Pattern\Char("abc"));

echo $regex; // "/abc/"
```
You can set or get the characters of the class with `setChar` and `getChar` methods.

Ideally this class should represent only one character, but to speed up the process of building the regex it accepts strings of any length and, since repetitions are supported only on single characters, if you set a repetition on a Char that contains a string longer than one character, it will be rendered as a non matching subpattern.

## GenericCharType
The class `REBuilder\Pattern\GenericCharType` represents a generic character type like:
* \w: word characters
* \d: decimal digits
* \s: whitespaces
You can find the complete list of generic character types in [PHP documentation](http://php.net/manual/en/regexp.reference.escape.php).

It can be added using `addGenericCharType` or `addGenericCharTypeAndContinue`, this functions accept the identifier of the generic char type:
```php
$regex->addGenericCharType("w");

//or

$regex->addChild(new REBuilder\Pattern\GenericCharType("w"));

echo $regex; // "/\w/"
```
You can set or get the generic char type identifier using `setIdentifier` and `getIdentifier` methods.

Note that this class throws exceptions if you set invalid identifiers.

## Dot
The class `REBuilder\Pattern\Dot` represents a dot as described in [PHP documentation](http://php.net/manual/en/regexp.reference.dot.php), that matches any character. It can be added using `addDot` or `addDotAndContinue`:
```php
$regex->addDot();

//or

$regex->addChild(new REBuilder\Pattern\Dot());

echo $regex; // "/./"
```
In UTF-8 mode if you want to match a single byte you can use the `REBuilder\Pattern\Byte` class with `addByte` or `addByteAndContinue`.