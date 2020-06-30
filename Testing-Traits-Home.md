Testing traits are meant to assist in certain testing situations where you want to add certain characteristics (traits) to your mocks without writing the code from scratch.  I find the Mockery syntax more intuitive than the stock syntax from PHPUnit, and the traits in this package reflect Mockery usage.

There are several traits available, as follows:

MockeryArrayAccessTrait.  Allows your mock to exhibit behavior like an array.  You can use syntax like $a = $mock[$key], $mock[$key] = 'foo', etc.

MockeryIteratorTrait.  Sets up your mock to exhibit Iterator interface, e.g. foreach($mock as $item) { do something }

MockeryNonNegativeIntegerValidatorTrait.  Creates a mock of pvc\validator\ValidatorInterface and gives it a method called validate that returns true if the argument is greater than or equal to zero.  This is admittedly pedantic:  The code to produce the mock is exactly the same as the actual code for pvc\validator\numeric\ValidatorNonNegativeInteger, but the things we do to keep unit testing pure......



