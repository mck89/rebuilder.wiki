# Character classes
Character classes are sets of characters, any one of which can occur in an input string for a match to succeed, you can read more about them on [PHP documentation](http://php.net/manual/en/regexp.reference.character-classes.php).

## CharClass
To create a character class you can use `addCharClass` and `addCharClassAndContinue`, these functions take one optional parameter that indicates if the character class is negated:
```php
$regex
      ->addCharClass()
            ->addChar("ab");
echo $regex; // "/[ab]/"

//Negated char class
$regex
      ->addCharClass(true)
            ->addChar("ab");
echo $regex; // "/[^ab]/"
```
You can set and get the negate flag using `setNegate` and `getNegate` methods;

Note that not all the patterns can be added to character classes, if you want to test if a pattern can be added you can use the `canBeAddedToCharClass` method:
```php
$class = new REBuilder\Pattern\CharClass();
$char = new REBuilder\Pattern\Char();
if ($char->canBeAddedToCharClass()) {
      $class->addChild($char);
}
```

## CharClassRange
Class `Rebuilder\Pattern\CharClassRange` represents a character class ranges, that define a range of characters to match:
```php
$regex
      ->addCharClass()
            ->addCharClassRange()
                  ->addCharAndContinue("a")
                  ->addCharAndContinue("z");
echo $regex; // "/[a-z]/"
```
The first child is the start of the range, the second is the end.

You can also use `setStart` and `getStart` methods to set and get the start pattern and `setEnd` and `getEnd`
to set and get the end pattern.

Note that character class ranges can be added only to character classes. Note also that not all the patterns can be used to compose ranges, if you want to check if a pattern can be used in ranges you can use the `canBeAddedToCharClassRange` method.

## PosixCharClass
Character classes can contain also some special characters sets, these are represented by the `REBuilder\Pattern\PosixCharClass` class that can be added to character classes using `addPosixCharClass` and `addPosixCharClassAndContinue` methods:
```php
$regex
      ->addCharClass()
            ->addPosixCharClass("alnum");
echo $regex; // "/[[:alnum:]]/"
```
These class can also be negated by passin true as second argument.

You can get and set the class using `getClass` and `setClass` methods and get and set the negate flag using `getNegate` and `setNegate`.

Note that Posix character classes can be added only to character classes and the class can be one of the valid Posix character classes listen in [PHP documentation](http://php.net/manual/en/regexp.reference.character-classes.php).