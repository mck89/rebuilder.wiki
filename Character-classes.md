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
      ->addCharClass(true)
            ->addCharClassRange()
                  ->addCharAndContinue("a")
                  ->addCharAndContinue("b");
echo $regex; // "/[a-b]/"
```
The first child is the start of the range, the second is the end.

You can also use `setStart` and `getStart` methods to set and get the start pattern and `setEnd` and `getEnd`
to set and get the end pattern.

Note that character class ranges can be added only to character classes.