# Assertions
Assertions are tests on patterns that does not actually consume any characters. In REBuilder assertions are instances of `REBuilder\Pattern\Assertion` class and can be added using `addAssertion`.

There are two types of assertions that can be defined by the first argument of `addAssertion` or assertions class constructor:
* Lookahead: this assertion analyze everything that comes after the current point ad must be added after a pattern.
* Lookbehind: this assertion analyze everything that comes before the current point ad must be added before a pattern.

For example to match "a" only if it is followed by "b" you must create a lookahead assertion:
```php
$regex
      ->addCharAndContinue("a")
      ->addAssertion()
            ->addChar("b");

echo $regex; // "/a(?=b)/"
```

If you want to match "a" only if it comes after "b" you must create a lookbehind assertion:
```php
$regex
      ->addAssertion(false)
            ->addCharAndContinue("b")
            ->getParent()
      ->addChar("a");

echo $regex; // "/(?<=b)a/"
```

The second boolean argument indicates (if true) if the test must be negative, so it will match only if the pattern does not preceed (lookahead) or does not follow (lookbehind) the patterns in the assertion.