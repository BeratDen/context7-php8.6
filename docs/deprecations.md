# Deprecations in PHP 8.6

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This document covers every entry of section 4, "Deprecated Functionality" (lines 554-698), of the `UPGRADING` file at the php-src tag `php-8.6.0`, grouped by component in the order `UPGRADING` uses. Changes that already break code in PHP 8.6 are in `backward-incompatible-changes.md`; an ordered upgrade procedure is in `migration-checklist.md`.

How the examples were produced:

- Every example is a complete script that was run on PHP 8.6.0 with `php -d error_reporting=E_ALL -d display_errors=1`, the script being read from standard input. This is why messages name the file as `Standard input code`.
- Every output block is copied from such a run, so the deprecation messages are the ones PHP 8.6.0 emits. Several of them differ in wording from the text proposed in the RFC.
- Examples under BZ2, GMP, Mbstring and MySQLi, and the replacements that use `Collator`, need that extension to be loaded.

About removal: most entries come from the RFC "Deprecations for PHP 8.6" (https://wiki.php.net/rfc/deprecations_php_8_6). Its introduction says: "The RFC proposes to deprecate the listed functionality in PHP 8.6 and remove it in PHP 9 (except where otherwise noted)", and its "Backward Incompatible Changes" section says: "The actual removal of the affected functionality will happen no earlier than PHP 9." A `Removal:` line appears below only for entries that have an RFC stating this; entries without an RFC say nothing about removal.

## Core

### Class constant named namespace

Deprecated: using `namespace` as a class constant name. The notice is raised for constants of classes, interfaces, traits and enums; the example uses both `NAMESPACE` and `namespace`.

```php
<?php
class Route
{
    const NAMESPACE = 'App\\Http';
}

interface HasNamespace
{
    const namespace = 'App';
}

trait NamespaceAware
{
    const NAMESPACE = 'App';
}

enum Area
{
    const NAMESPACE = 'App';
}

echo Route::NAMESPACE, "\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Declaring class constant called 'namespace' is deprecated in Standard input code on line 4

Deprecated: Declaring interface constant called 'namespace' is deprecated in Standard input code on line 9

Deprecated: Declaring trait constant called 'namespace' is deprecated in Standard input code on line 14

Deprecated: Declaring enum constant called 'namespace' is deprecated in Standard input code on line 19
App\Http
```

Replacement: the RFC says that affected code can migrate by renaming the member to a name like `NAMESPACE_NAME`. It also states that methods and static class properties named `namespace` are not affected.

```php
<?php
// Rename suggested by the RFC
class Route
{
    const NAMESPACE_NAME = 'App\\Http';
}

echo Route::NAMESPACE_NAME, "\n";
```

Output on PHP 8.6.0:

```text
App\Http
```

```php
<?php
// Methods and static properties named "namespace" are not affected.
class Route
{
    public static string $namespace = 'App';

    public static function namespace(): string
    {
        return self::$namespace;
    }
}

echo Route::namespace(), "\n";
```

Output on PHP 8.6.0:

```text
App
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9. The stated goal is to later promote `namespace` to a fully reserved keyword.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L558-L559 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_using_namespace_as_a_class_constant_name

### return in a finally block

Deprecated: using the `return` statement in a `finally` block. The notice is emitted at compile time; runtime behaviour does not change.

```php
<?php
function load(): array
{
    try {
        throw new RuntimeException('lost');
    } finally {
        return [];
    }
}

var_dump(load());
```

Output on PHP 8.6.0:

```text
Deprecated: Returning from a finally block is deprecated in Standard input code on line 7
array(0) {
}
```

Replacement: No replacement is named in the source. The RFC states that returning from a `finally` block is never the only way to express a result and that the same outcome can always be written without it.

Suggested replacement (not from UPGRADING): return after the `try` statement.

```php
<?php
// Suggested replacement (not from UPGRADING): return after the try statement
function load(): array
{
    $result = [];
    try {
        $result = ['loaded'];
    } finally {
        echo "cleanup\n";
    }

    return $result;
}

var_dump(load());
```

Output on PHP 8.6.0:

```text
cleanup
array(1) {
  [0]=>
  string(6) "loaded"
}
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L560-L561 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_returning_from_a_finally_block

### Nullable return type on `__debugInfo()`

Deprecated: specifying a return type of `array|null` or `?array` for `__debugInfo()`. The notice is emitted when the class is declared, whether or not the method returns `null`.

Replacement: specify `array` instead (from `UPGRADING`). The notice itself asks to make the return type non-nullable and return an empty array.

```php
<?php
class Nullable
{
    public function __debugInfo(): ?array
    {
        return ['x' => 1];
    }
}

class Union
{
    public function __debugInfo(): array|null
    {
        return ['x' => 1];
    }
}

class Fixed
{
    public function __debugInfo(): array
    {
        return ['x' => 1];
    }
}

var_dump(new Fixed);
```

Output on PHP 8.6.0:

```text
Deprecated: Returning null from Nullable::__debugInfo() is deprecated, make the return type non-nullable and return an empty array instead in Standard input code on line 4

Deprecated: Returning null from Union::__debugInfo() is deprecated, make the return type non-nullable and return an empty array instead in Standard input code on line 12
object(Fixed)#1 (1) {
  ["x"]=>
  int(1)
}
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L562-L563

### Returning a value from `__construct()` or `__destruct()`

Deprecated: returning values from `__construct()` and `__destruct()`. The notice is emitted at compile time for `return <expression>;`.

```php
<?php
class Foo
{
    public function __construct()
    {
        return 123;
    }

    public function __destruct()
    {
        return 123;
    }
}

class Bar
{
    public function __construct(bool $skip)
    {
        if ($skip) {
            return; // a return without a value stays legal
        }
        echo "constructing\n";
    }
}

new Bar(true);
new Bar(false);
```

Output on PHP 8.6.0:

```text
Deprecated: Returning a value from a constructor is deprecated in Standard input code on line 6

Deprecated: Returning a value from a destructor is deprecated in Standard input code on line 11
constructing
```

Replacement: No replacement is named in the source. The RFC keeps `return;` without an expression legal (it is used in the example above to skip the rest of the constructor), and keeps manual calls to `__construct()` and `__destruct()` legal.

Removal: the RFC states "Deprecation in the next PHP version (8.6). Removal in the first major after that", and that starting with the next major version, returning a value shall emit a compile-time error.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L564-L565 | RFC: https://wiki.php.net/rfc/deprecate-return-value-from-construct

### `__construct()` or `__destruct()` as a Generator

Deprecated: making `__construct()` or `__destruct()` a Generator, that is, using `yield` inside them.

```php
<?php
class Baz
{
    public function __construct()
    {
        yield 123;
    }

    public function __destruct()
    {
        yield 123;
    }
}

echo "declared\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Making a constructor a Generator is deprecated in Standard input code on line 4

Deprecated: Making a destructor a Generator is deprecated in Standard input code on line 9
declared
```

Replacement: No replacement is named in the source.

Removal: the RFC states "Deprecation in the next PHP version (8.6). Removal in the first major after that".

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L566-L567 | RFC: https://wiki.php.net/rfc/deprecate-return-value-from-construct

### Function named readonly

Deprecated: naming a function `readonly`. The notice is emitted for the declaration.

```php
<?php
function readonly(bool $flag = true): string
{
    return $flag ? 'readonly' : '';
}

echo readonly(), "\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Calling a function "readonly" is deprecated since 8.6 in Standard input code on line 2
readonly
```

Replacement: No replacement is named in the source.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L568-L569 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_the_possibility_to_name_a_function_readonly

### let and is as identifiers

Deprecated: using `let` or `is` as the name of a class, interface, trait, enum, function, or constant (including via `define()`), as the alias passed to `class_alias()`, or as the alias name in a `use`, `use function`, or `use const` declaration. The RFC gives the purpose: reserving `let` as a possible keyword for block scoping and `is` for pattern matching.

Class, interface, function and constant declarations:

```php
<?php
namespace App;

class let {}
interface is {}
function let() {}
function is() {}
const let = 1;
const is = 2;

echo "declared\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Using "let" as a class name is deprecated since 8.6 in Standard input code on line 4

Deprecated: Using "is" as an interface name is deprecated since 8.6 in Standard input code on line 5

Deprecated: Calling a function "let" is deprecated since 8.6 in Standard input code on line 6

Deprecated: Calling a function "is" is deprecated since 8.6 in Standard input code on line 7

Deprecated: Calling a constant "let" is deprecated since 8.6 in Standard input code on line 8

Deprecated: Calling a constant "is" is deprecated since 8.6 in Standard input code on line 9
declared
```

Trait and enum declarations:

```php
<?php
namespace App;

trait let {}
enum is {}

echo "declared\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Using "let" as a trait name is deprecated since 8.6 in Standard input code on line 4

Deprecated: Using "is" as an enum name is deprecated since 8.6 in Standard input code on line 5
declared
```

`define()` and `class_alias()`, including namespaced names:

```php
<?php
define('let', 1);
define('App\is', 2);
class_alias(stdClass::class, 'is');
class_alias(stdClass::class, 'App\let');

echo "defined\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Calling a constant "let" is deprecated since 8.6 in Standard input code on line 2

Deprecated: Calling a constant "is" is deprecated since 8.6 in Standard input code on line 3

Deprecated: Using "is" as a class alias is deprecated since 8.6 in Standard input code on line 4

Deprecated: Using "let" as a class alias is deprecated since 8.6 in Standard input code on line 5
defined
```

Alias names in `use`, `use function` and `use const` declarations:

```php
<?php
namespace App;

use ArrayObject as let;
use ArrayIterator as is;
use function strlen as is;
use function strtoupper as let;
use const PHP_EOL as let;
use const PHP_INT_SIZE as is;

echo is('abc'), let;
```

Output on PHP 8.6.0:

```text
Deprecated: Using "let" as a class name is deprecated in Standard input code on line 4

Deprecated: Using "is" as a class name is deprecated in Standard input code on line 5

Deprecated: Using "is" as a function name is deprecated since 8.6 in Standard input code on line 6

Deprecated: Using "let" as a function name is deprecated since 8.6 in Standard input code on line 7

Deprecated: Using "let" as a constant name is deprecated since 8.6 in Standard input code on line 8

Deprecated: Using "is" as a constant name is deprecated since 8.6 in Standard input code on line 9
3
```

Replacement: No replacement is named in the source.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L570-L575 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_using_let_as_an_identifier and https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_using_is_as_an_identifier

### _ as a constant name or use alias

Deprecated: using `_` as a constant name (via `const` or `define()`), or as the alias name for a class or constant in a `use` declaration. This extends the PHP 8.4 deprecation of `_` as a class name.

Constants:

```php
<?php
namespace App {
    const _ = 1;
}

namespace {
    define('_', 2);
    echo "done\n";
}
```

Output on PHP 8.6.0:

```text
Deprecated: Calling a constant "_" is deprecated since 8.6 in Standard input code on line 3

Deprecated: Calling a constant "_" is deprecated since 8.6 in Standard input code on line 7
done
```

Alias names:

```php
<?php
namespace App;

use ArrayObject as _;
use const PHP_VERSION as _;

echo "done\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Using "_" as a class name is deprecated in Standard input code on line 4

Deprecated: Using "_" as a constant name is deprecated since 8.6 in Standard input code on line 5
done
```

Replacement: No replacement is named in the source.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L576-L579 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_using_as_a_constant_and_compile_time_alias

### define() with a third argument

Deprecated: passing a 3rd argument (`$case_insensitive`) to `define()`. Passing `false` raises the deprecation; passing `true` raises the deprecation and, in addition, a warning.

```php
<?php
define('FIRST', 1, false);
define('SECOND', 2, true);

var_dump(FIRST, SECOND);
```

Output on PHP 8.6.0:

```text
Deprecated: define(): Argument #3 ($case_insensitive) is ignored and treated as false since declaration of case-insensitive constants is no longer supported, passing the argument explicitly is unnecessary in Standard input code on line 2

Deprecated: define(): Argument #3 ($case_insensitive) is ignored and treated as false since declaration of case-insensitive constants is no longer supported, passing the argument explicitly is unnecessary in Standard input code on line 3

Warning: define(): Argument #3 ($case_insensitive) is ignored since declaration of case-insensitive constants is no longer supported, this will be an error in PHP 9.0 in Standard input code on line 3
int(1)
int(2)
```

Replacement: omit the argument. The message states that passing the argument explicitly is unnecessary.

```php
<?php
define('FIRST', 1);

var_dump(FIRST);
```

Output on PHP 8.6.0:

```text
int(1)
```

Removal: the RFC proposes to convert the warning for `true` to an error in PHP 9.0, and says that the value can be removed entirely at that point.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L580-L581 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_define_with_case_insensitive_being_specified

### is_a() and is_subclass_of() with a string when $allow_string is false

Deprecated: calling `is_a()` or `is_subclass_of()` with a string as the first argument when `$allow_string` is `false`. The functions return `false` in that case, as shown.

```php
<?php
var_dump(is_a('ArrayObject', 'Countable', false));
var_dump(is_subclass_of('ArrayObject', 'Countable', false));
```

Output on PHP 8.6.0:

```text
Deprecated: Calling is_a() with a string when $allow_string is false in Standard input code on line 2
bool(false)

Deprecated: Calling is_subclass_of() with a string when $allow_string is false in Standard input code on line 3
bool(false)
```

Replacement: the RFC's proposed message describes it: if the class should not be autoloaded, check `class_exists()` and then call the function with `$allow_string = true` if the class is already loaded.

```php
<?php
// Approach described in the RFC: check class_exists() without autoloading,
// then call the function with $allow_string = true.
var_dump(class_exists('ArrayObject', false) && is_a('ArrayObject', 'Countable', true));
var_dump(class_exists('ArrayObject', false) && is_subclass_of('ArrayObject', 'Countable', true));
```

Output on PHP 8.6.0:

```text
bool(true)
bool(true)
```

Removal: the RFC states "This will be bumped to an error in PHP 9.0" for both functions.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L582-L585 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_a_with_string_when_allow_string_is_false and https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_subclass_of_with_string_when_allow_string_is_false

## BZ2

### Object as parameters of the bzip2.compress and bzip2.decompress stream filters

Deprecated: passing an object for the Bzip2 compression or decompression stream filter parameters.

```php
<?php
$stream = fopen('php://memory', 'w+');

$parameters = new stdClass;
$parameters->blocks = 9;
stream_filter_append($stream, 'bzip2.compress', STREAM_FILTER_WRITE, $parameters);

$parameters = new stdClass;
$parameters->small = true;
stream_filter_append($stream, 'bzip2.decompress', STREAM_FILTER_READ, $parameters);
```

Output on PHP 8.6.0:

```text
Deprecated: stream_filter_append(): Passing an object for filter parameters for bzip2.compress is deprecated, call get_object_vars() first instead in Standard input code on line 6

Deprecated: stream_filter_append(): Passing an object for filter parameters for bzip2.decompress is deprecated, call get_object_vars() first instead in Standard input code on line 10
```

Replacement: use `get_object_vars()` on the object instead (from `UPGRADING`).

```php
<?php
$stream = fopen('php://memory', 'w+');

$parameters = new stdClass;
$parameters->blocks = 9;
$filter = stream_filter_append($stream, 'bzip2.compress', STREAM_FILTER_WRITE, get_object_vars($parameters));

var_dump(is_resource($filter));
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L588-L590 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_as_parameters_to_the_bzip2decompress_and_bzip2compress_stream_filters

## GMP

### Float right operand that loses precision in GMP shift and exponentiation operators

Deprecated: the shift (`<<`, `>>`) and exponentiation (`**`) operators on `GMP` objects now emit a deprecation warning when converting a float right operand to `int` loses precision.

```php
<?php
$n = gmp_init(2);

echo gmp_strval($n ** 3.5), "\n";
echo gmp_strval($n << 1.5), "\n";
echo gmp_strval($n >> 0.5), "\n";

// A float without a fractional part converts without loss.
echo gmp_strval($n ** 3.0), "\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Implicit conversion from float 3.5 to int loses precision in Standard input code on line 4
8

Deprecated: Implicit conversion from float 1.5 to int loses precision in Standard input code on line 5
4

Deprecated: Implicit conversion from float 0.5 to int loses precision in Standard input code on line 6
2
8
```

Replacement: No replacement is named in the source.

Suggested replacement (not from UPGRADING): convert the operand to `int` explicitly.

```php
<?php
// Suggested replacement (not from UPGRADING): convert the operand explicitly
$n = gmp_init(2);

echo gmp_strval($n ** (int) 3.5), "\n";
echo gmp_strval($n << (int) 1.5), "\n";
```

Output on PHP 8.6.0:

```text
8
4
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L593-L595

## Mbstring

### Mbregex functions (mb_ereg family)

Deprecated: Mbregex, because the underlying Oniguruma library is no longer maintained. Calling any of the Mbregex functions emits a deprecation.

```php
<?php
var_dump(mb_ereg('b+', 'abbc'));
var_dump(mb_ereg_replace('b+', 'X', 'abbc'));
var_dump(mb_split(',', 'a,b'));
var_dump(mb_regex_encoding());
```

Output on PHP 8.6.0:

```text
Deprecated: Function mb_ereg() is deprecated since 8.6, because the underlying library is no longer maintained in Standard input code on line 2
bool(true)

Deprecated: Function mb_ereg_replace() is deprecated since 8.6, because the underlying library is no longer maintained in Standard input code on line 3
string(3) "aXc"

Deprecated: Function mb_split() is deprecated since 8.6, because the underlying library is no longer maintained in Standard input code on line 4
array(2) {
  [0]=>
  string(1) "a"
  [1]=>
  string(1) "b"
}

Deprecated: Function mb_regex_encoding() is deprecated since 8.6, because the underlying library is no longer maintained in Standard input code on line 5
string(5) "UTF-8"
```

The mbstring functions that PHP 8.6.0 marks as deprecated, listed by reflection:

```php
<?php
foreach (get_extension_funcs('mbstring') as $function) {
    if ((new ReflectionFunction($function))->isDeprecated()) {
        echo $function, "\n";
    }
}
```

Output on PHP 8.6.0:

```text
mb_regex_encoding
mb_ereg
mb_eregi
mb_ereg_replace
mb_eregi_replace
mb_ereg_replace_callback
mb_split
mb_ereg_match
mb_ereg_search
mb_ereg_search_pos
mb_ereg_search_regs
mb_ereg_search_init
mb_ereg_search_getregs
mb_ereg_search_getpos
mb_ereg_search_setpos
mb_regex_set_options
```

The constant `MB_ONIGURUMA_VERSION` is deprecated as well. The RFC's list of affected items also contains the php.ini options `mbstring.regex_retry_limit` and `mbstring.regex_stack_limit`; setting them with `ini_set()` raises nothing in PHP 8.6.0:

```php
<?php
var_dump(is_string(MB_ONIGURUMA_VERSION));
var_dump(ini_set('mbstring.regex_retry_limit', '1000') !== false);
var_dump(ini_set('mbstring.regex_stack_limit', '100000') !== false);
```

Output on PHP 8.6.0:

```text
Deprecated: Constant MB_ONIGURUMA_VERSION is deprecated since 8.6, because the underlying library is no longer maintained in Standard input code on line 2
bool(true)
bool(true)
bool(true)
```

Replacement: No replacement is named in the source. The RFC presents an external extension, `mb_onig` (https://github.com/youkidearitai/mb_onig, installable with `pie install mb_onig/mb_onig`), as the way to keep using the Mbregex functions.

> Unverified: the `mb_onig` extension was not installed or run for this document; the statement above repeats the RFC.

Suggested replacement (not from UPGRADING): for UTF-8 input, the PCRE functions with the `/u` modifier. This was run only for the simple patterns shown below.

```php
<?php
// Suggested replacement (not from UPGRADING): PCRE with the /u modifier, for UTF-8 input
var_dump(preg_match('/b+/u', 'abbc'));
var_dump(preg_replace('/b+/u', 'X', 'abbc'));
var_dump(preg_split('/,/u', 'a,b'));
```

Output on PHP 8.6.0:

```text
int(1)
string(3) "aXc"
array(2) {
  [0]=>
  string(1) "a"
  [1]=>
  string(1) "b"
}
```

Removal: the RFC states "Deprecate for 8.6 and remove in 9.0."

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L598-L600 | RFC: https://wiki.php.net/rfc/eol-oniguruma

### mb_convert_variables() with an object

Deprecated: passing objects to `mb_convert_variables()`.

```php
<?php
$object = new stdClass;
$object->name = "caf\xE9";

var_dump(mb_convert_variables('UTF-8', 'ISO-8859-1', $object));
var_dump(bin2hex($object->name));
```

Output on PHP 8.6.0:

```text
Deprecated: mb_convert_variables(): Passing an object for argument #3 $vars to mb_convert_variables() is deprecated, call get_object_vars() first instead in Standard input code on line 5
string(10) "ISO-8859-1"
string(10) "636166c3a9"
```

Replacement: the deprecation message says to call `get_object_vars()` first. The call then converts the array returned by `get_object_vars()`; the example reads the converted value from that array. The RFC adds that `mb_convert_encoding()` achieves the same and converts arrays recursively.

```php
<?php
$object = new stdClass;
$object->name = "caf\xE9";

$vars = get_object_vars($object);
var_dump(mb_convert_variables('UTF-8', 'ISO-8859-1', $vars));
var_dump(bin2hex($vars['name']));

// The RFC also points to mb_convert_encoding(), which converts arrays recursively.
var_dump(bin2hex(mb_convert_encoding(get_object_vars($object), 'UTF-8', 'ISO-8859-1')['name']));
```

Output on PHP 8.6.0:

```text
string(10) "ISO-8859-1"
string(10) "636166c3a9"
string(10) "636166c3a9"
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L601-L602 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_vars_parameter_of_mb_convert_variables

## MySQLi

### mysqli_get_charset() and mysqli::get_charset()

Deprecated: the `mysqli_get_charset()` function and the `mysqli::get_charset()` method.

The example uses an unconnected `mysqli` object, so each call fails with an `Error` after the deprecation has been reported.

```php
<?php
mysqli_report(MYSQLI_REPORT_OFF);
$mysqli = mysqli_init(); // not connected: the calls fail after the deprecation is reported

try {
    $mysqli->get_charset();
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    mysqli_get_charset($mysqli);
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Deprecated: Method mysqli::get_charset() is deprecated since 8.6, did you mean mysqli_character_set_name()? in Standard input code on line 6
Error: mysqli object is not fully initialized

Deprecated: Function mysqli_get_charset() is deprecated since 8.6, did you mean mysqli_character_set_name()? in Standard input code on line 12
Error: mysqli object is not fully initialized
```

Replacement: the RFC proposes to remove the function "without a substitute". For the name of the current character set, the deprecation message points to `mysqli_character_set_name()`.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L605-L606 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_mysqli_get_charset

### mysqli_stmt_init(), mysqli::stmt_init() and mysqli_stmt constructed without $query

Deprecated: the `mysqli_stmt_init()` function, the `mysqli::stmt_init()` method, and calling the `mysqli_stmt` constructor without providing the `$query` parameter.

The example uses an unconnected `mysqli` object, so each call fails with an `Error` after the deprecation has been reported.

```php
<?php
mysqli_report(MYSQLI_REPORT_OFF);
$mysqli = mysqli_init(); // not connected: the calls fail after the deprecation is reported

try {
    $mysqli->stmt_init();
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    mysqli_stmt_init($mysqli);
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Deprecated: Method mysqli::stmt_init() is deprecated since 8.6, use mysqli::prepare() instead in Standard input code on line 6
Error: mysqli object is not fully initialized

Deprecated: Function mysqli_stmt_init() is deprecated since 8.6, use mysqli_prepare() instead in Standard input code on line 12
Error: mysqli object is not fully initialized
```

Replacement: `mysqli::prepare()` / `mysqli_prepare()`, as the messages say. For the constructor, pass the query as the second argument.

The constructor deprecation is only reached with a connected `mysqli` object. Its message in `ext/mysqli/mysqli.c` at the tag is `Instantiation of mysqli_stmt without providing the $query parameter is deprecated` (https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli.c#L676).

> Not executed: needs a MySQL server. The two forms are the ones given in the RFC.

```php
<?php
$mysqli = new mysqli('localhost', 'user', 'password', 'database');

// Deprecated: no $query argument
$stmt = new mysqli_stmt($mysqli);
$stmt->prepare('SELECT 1');

// Not deprecated
$stmt = new mysqli_stmt($mysqli, 'SELECT 1');
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L607-L610 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_mysqlistmt_init

## Reflection

### ReflectionProperty::setValue() with an object of another class

Deprecated: for an instance property, calling `ReflectionProperty::setValue()` with an object that is not an instance of the class on which the property was declared. For a static property, the first argument may still be `null` or an object of any class ([ext/reflection/php_reflection.c L5911-L5945](https://github.com/php/php-src/blob/php-8.6.0/ext/reflection/php_reflection.c#L5911-L5945)).

```php
<?php
class Foo
{
    public mixed $value = null;
}

#[AllowDynamicProperties]
class Bar {}

$property = new ReflectionProperty(Foo::class, 'value');
$bar = new Bar();

$property->setValue($bar, true);
var_dump($bar->value);
```

Output on PHP 8.6.0:

```text
Deprecated: Calling ReflectionProperty::setValue() with a given object that is not an instance of the class this property was declared in is deprecated in Standard input code on line 13
bool(true)
```

For a static property, both forms below remain valid without a deprecation:

```php
<?php
class StaticSetting
{
    public static int $value = 0;
}

$property = new ReflectionProperty(StaticSetting::class, 'value');
$property->setValue(new stdClass(), 42);
var_dump(StaticSetting::$value);
$property->setValue(null, 43);
var_dump(StaticSetting::$value);
```

Output on PHP 8.6.0:

```text
int(42)
int(43)
```

Replacement: No replacement is named in the source. The RFC notes that when the property does not exist on the target object, the call "is no better than using a normal assignment".

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L613-L615 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionpropertysetvalue_and_reflectionpropertysetrawvalue_with_wrong_types

### ReflectionProperty::setRawValue() with an object of another class

Deprecated: calling `ReflectionProperty::setRawValue()` with an object that is not an instance of the class on which the property was declared.

```php
<?php
class Foo
{
    public mixed $value = null;
}

#[AllowDynamicProperties]
class Bar {}

$property = new ReflectionProperty(Foo::class, 'value');
$bar = new Bar();

$property->setRawValue($bar, true);
var_dump($bar->value);
```

Output on PHP 8.6.0:

```text
Deprecated: Calling ReflectionProperty::setRawValue() with a given object that is not an instance of the class this property was declared in is deprecated in Standard input code on line 13
bool(true)
```

Replacement: No replacement is named in the source.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L616-L618 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionpropertysetvalue_and_reflectionpropertysetrawvalue_with_wrong_types

### ReflectionMethod::invoke() and invokeArgs() with an object for a static method

Deprecated: calling `ReflectionMethod::invoke()` or `ReflectionMethod::invokeArgs()` with an object and a static method.

```php
<?php
class Math
{
    public static function double(int $n): int
    {
        return $n * 2;
    }
}

$method = new ReflectionMethod(Math::class, 'double');

var_dump($method->invoke(new Math(), 21));
var_dump($method->invokeArgs(new Math(), [21]));
```

Output on PHP 8.6.0:

```text
Deprecated: Calling ReflectionMethod::invoke() for static method Math::double() does not need an object parameter in Standard input code on line 12
int(42)

Deprecated: Calling ReflectionMethod::invokeArgs() for static method Math::double() does not need an object parameter in Standard input code on line 13
int(42)
```

Replacement: No replacement is named in the source. The RFC explains that the object is ignored entirely for static methods.

Suggested replacement (not from UPGRADING): pass `null`.

```php
<?php
class Math
{
    public static function double(int $n): int
    {
        return $n * 2;
    }
}

$method = new ReflectionMethod(Math::class, 'double');

var_dump($method->invoke(null, 21));
var_dump($method->invokeArgs(null, [21]));
```

Output on PHP 8.6.0:

```text
int(42)
int(42)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L619-L621 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionmethodinvoke_and_reflectionmethodinvokeargs_with_objects_for_static_methods

## Session

### session_set_save_handler() with an object lacking create_sid() and validateId()

Deprecated: passing an object that does not implement the `create_sid()` and `validateId()` methods to `session_set_save_handler()`.

In the output, the two `Deprecated` lines belong to this entry. The two `Warning` lines come from declaring the class and belong to the next entry.

```php
<?php
ob_start(); // keep the messages from sending headers before the handler is registered

class MinimalHandler implements SessionHandlerInterface
{
    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function write(string $id, string $data): bool { return true; }
    public function destroy(string $id): bool { return true; }
    public function gc(int $max_lifetime): int|false { return 0; }
}

session_set_save_handler(new MinimalHandler());
```

Output on PHP 8.6.0:

```text
Warning: Class MinimalHandler implementing SessionHandlerInterface is missing the create_sid() method which will be required in PHP 9.0 in Standard input code on line 4

Warning: Class MinimalHandler implementing SessionHandlerInterface is missing the validateId() method which will be required in PHP 9.0 in Standard input code on line 4

Deprecated: session_set_save_handler(): Providing an object to argument #1 ($sessionhandler) which does not have the create_sid() method defined is deprecated in Standard input code on line 14

Deprecated: session_set_save_handler(): Providing an object to argument #1 ($sessionhandler) which does not have the validateId() method defined is deprecated in Standard input code on line 14
```

Replacement: define both methods on the handler. The RFC gives the reason: they are required for well-defined behaviour with `session.use_strict_mode`, whose default changed to `1` in PHP 8.6.

```php
<?php
ob_start();

class CompleteHandler implements SessionHandlerInterface
{
    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function write(string $id, string $data): bool { return true; }
    public function destroy(string $id): bool { return true; }
    public function gc(int $max_lifetime): int|false { return 0; }
    public function create_sid(): string { return bin2hex(random_bytes(16)); }
    public function validateId(string $id): bool { return true; }
}

var_dump(session_set_save_handler(new CompleteHandler()));
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

> Note: the RFC link printed in `UPGRADING` ends in an anchor that does not exist on the RFC page. The link below uses the anchor that the page defines.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L624-L626 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_passing_a_sessionhandler_object_to_session_set_save_handler_which_does_not_contain_the_create_sid_and_validateid_methods

### SessionHandlerInterface implementations without create_sid() or validateId()

Deprecated: implementing `SessionHandlerInterface` on a class which does not define the `create_sid()` or `validateId()` methods, because those methods will be moved from `SessionUpdateTimestampHandlerInterface` and `SessionIdInterface` to `SessionHandlerInterface`.

> Note: `UPGRADING` calls this a deprecation. PHP 8.6.0 reports it as a `Warning` (level `E_WARNING`), which is also what the RFC proposes. Code that filters on `E_DEPRECATED` will not see it.

```php
<?php
class MinimalHandler implements SessionHandlerInterface
{
    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function write(string $id, string $data): bool { return true; }
    public function destroy(string $id): bool { return true; }
    public function gc(int $max_lifetime): int|false { return 0; }
}

echo "class declared\n";
```

Output on PHP 8.6.0:

```text
Warning: Class MinimalHandler implementing SessionHandlerInterface is missing the create_sid() method which will be required in PHP 9.0 in Standard input code on line 2

Warning: Class MinimalHandler implementing SessionHandlerInterface is missing the validateId() method which will be required in PHP 9.0 in Standard input code on line 2
class declared
```

Replacement: define `create_sid()` and `validateId()` on the class (see the previous entry for a complete handler).

Removal: the messages state that the methods will be required in PHP 9.0. The RFC adds that in PHP 9 the `validateId()` method would be removed from `SessionUpdateTimestampHandlerInterface`.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L627-L631 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_passing_a_sessionhandler_object_to_session_set_save_handler_which_does_not_contain_the_create_sid_and_validateid_methods

## SPL

### spl_classes()

Deprecated: the `spl_classes()` function.

```php
<?php
$classes = spl_classes();
var_dump(isset($classes['ArrayObject']));
```

Output on PHP 8.6.0:

```text
Deprecated: Function spl_classes() is deprecated since 8.6, use ReflectionExtension::getClassNames() instead in Standard input code on line 2
bool(true)
```

Replacement: `ReflectionExtension::getClassNames()` (from `UPGRADING`).

```php
<?php
// Replacement named by UPGRADING
$names = (new ReflectionExtension('SPL'))->getClassNames();
var_dump(in_array('ArrayObject', $names, true));
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L634-L636 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_spl_classes

### spl_object_hash()

Deprecated: the `spl_object_hash()` function.

```php
<?php
$object = new stdClass;

var_dump(strlen(spl_object_hash($object)));
```

Output on PHP 8.6.0:

```text
Deprecated: Function spl_object_hash() is deprecated since 8.6, consider using spl_object_id() instead in Standard input code on line 4
int(32)
```

Replacement: `spl_object_id()` (from `UPGRADING`). For code that needs an identifier in the format `spl_object_hash()` returns, the RFC gives an expression built on `spl_object_id()`.

```php
<?php
$object = new stdClass;

// Replacement named by UPGRADING
var_dump(is_int(spl_object_id($object)));

// Expression given in the RFC for code that needs the 32-character format
$hash = str_pad(dechex(spl_object_id($object)), 16, '0', STR_PAD_LEFT) . '0000000000000000';
var_dump(strlen($hash));
```

Output on PHP 8.6.0:

```text
bool(true)
int(32)
```

On PHP 8.6.0 that expression equals the value of `spl_object_hash()` (the `@` only silences the deprecation for this comparison):

```php
<?php
$object = new stdClass;

$fromId = str_pad(dechex(spl_object_id($object)), 16, '0', STR_PAD_LEFT) . '0000000000000000';
var_dump($fromId === @spl_object_hash($object));
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L637-L639 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_spl_object_hash

### ArrayIterator methods inherited from the ArrayObject implementation

Deprecated: the following `ArrayIterator` methods: `ArrayIterator::getFlags()`, `ArrayIterator::setFlags()`, `ArrayIterator::asort()`, `ArrayIterator::ksort()`, `ArrayIterator::uasort()`, `ArrayIterator::uksort()`, `ArrayIterator::natsort()`, `ArrayIterator::natcasesort()`, `ArrayIterator::unserialize()` and `ArrayIterator::serialize()`.

```php
<?php
$iterator = new ArrayIterator(['b' => 2, 'a' => 1]);

$iterator->getFlags();
$iterator->setFlags(0);
$iterator->asort();
$iterator->ksort();
$iterator->uasort(fn($x, $y) => $x <=> $y);
$iterator->uksort(fn($x, $y) => $x <=> $y);
$iterator->natsort();
$iterator->natcasesort();
$serialized = $iterator->serialize();
$iterator->unserialize($serialized);
```

Output on PHP 8.6.0:

```text
Deprecated: Method ArrayIterator::getFlags() is deprecated since 8.6 in Standard input code on line 4

Deprecated: Method ArrayIterator::setFlags() is deprecated since 8.6 in Standard input code on line 5

Deprecated: Method ArrayIterator::asort() is deprecated since 8.6 in Standard input code on line 6

Deprecated: Method ArrayIterator::ksort() is deprecated since 8.6 in Standard input code on line 7

Deprecated: Method ArrayIterator::uasort() is deprecated since 8.6 in Standard input code on line 8

Deprecated: Method ArrayIterator::uksort() is deprecated since 8.6 in Standard input code on line 9

Deprecated: Method ArrayIterator::natsort() is deprecated since 8.6 in Standard input code on line 10

Deprecated: Method ArrayIterator::natcasesort() is deprecated since 8.6 in Standard input code on line 11

Deprecated: Method ArrayIterator::serialize() is deprecated since 8.6 in Standard input code on line 12

Deprecated: Method ArrayIterator::unserialize() is deprecated since 8.6 in Standard input code on line 13
```

Replacement: No replacement is named in the source. The RFC states that these methods are not deprecated on `ArrayObject`:

```php
<?php
// The same methods are not deprecated on ArrayObject.
$object = new ArrayObject(['b' => 2, 'a' => 1]);

$object->ksort();
$object->setFlags(0);
echo implode(',', array_keys($object->getArrayCopy())), "\n";
```

Output on PHP 8.6.0:

```text
a,b
```

Suggested replacement (not from UPGRADING): sort the array before wrapping it in an `ArrayIterator`.

```php
<?php
// Suggested replacement (not from UPGRADING): sort the array, then wrap it
$data = ['b' => 2, 'a' => 1];
ksort($data);
$iterator = new ArrayIterator($data);

echo implode(',', array_keys(iterator_to_array($iterator))), "\n";
```

Output on PHP 8.6.0:

```text
a,b
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L640-L651 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_arrayiterator_methods_that_inherit_arrayobject_implementation

### SplFileObject CSV methods

Deprecated: the following `SplFileObject` methods: `SplFileObject::fgetcsv()`, `SplFileObject::fputcsv()`, `SplFileObject::setCsvControl()` and `SplFileObject::getCsvControl()`.

```php
<?php
$file = new SplTempFileObject();

$file->fputcsv(['a', 'b'], ',', '"', '');
$file->rewind();
echo implode('|', $file->fgetcsv(',', '"', '')), "\n";
$file->setCsvControl(';', '"', '');
echo implode('|', $file->getCsvControl()), "\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Method SplFileObject::fputcsv() is deprecated since 8.6 in Standard input code on line 4

Deprecated: Method SplFileObject::fgetcsv() is deprecated since 8.6 in Standard input code on line 6
a|b

Deprecated: Method SplFileObject::setCsvControl() is deprecated since 8.6 in Standard input code on line 7

Deprecated: Method SplFileObject::getCsvControl() is deprecated since 8.6 in Standard input code on line 8
;|"|
```

Replacement: No replacement is named in the source.

Suggested replacement (not from UPGRADING): the `fputcsv()` and `fgetcsv()` functions on a stream.

```php
<?php
// Suggested replacement (not from UPGRADING): the fputcsv() and fgetcsv() stream functions
$stream = fopen('php://memory', 'w+');

fputcsv($stream, ['a', 'b'], ',', '"', '');
rewind($stream);
echo implode('|', fgetcsv($stream, null, ',', '"', '')), "\n";
```

Output on PHP 8.6.0:

```text
a|b
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L652-L657 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_splfileobject_csv_methods

## Standard

### metaphone()

Deprecated: the `metaphone()` function.

```php
<?php
var_dump(metaphone('Thompson'));
```

Output on PHP 8.6.0:

```text
Deprecated: Function metaphone() is deprecated since 8.6, use a userland phonetic matching library instead in Standard input code on line 2
string(5) "0MPSN"
```

Replacement: `UPGRADING` says to use a userland phonetic matching library instead. It names no specific library.

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L660-L662 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_metaphone_function

### More than 16 filters in a php://filter URL

Deprecated: using more than 16 filters in a `php://filter` URL without configuring the `filter.max_filter_count` stream context option. This emits an `E_DEPRECATED` warning; the stream is still opened.

```php
<?php
$filters = implode('|', array_fill(0, 17, 'string.rot13'));
var_dump(file_get_contents("php://filter/$filters/resource=data://text/plain,hello"));

// 16 filters raise nothing
$filters = implode('|', array_fill(0, 16, 'string.rot13'));
var_dump(file_get_contents("php://filter/$filters/resource=data://text/plain,hello"));
```

Output on PHP 8.6.0:

```text
Deprecated: Using more than 16 filters in a php://filter URL is deprecated, set this limit using the stream context option max_filter_count, or use stream_filter_append in Standard input code on line 3
string(5) "uryyb"
string(5) "hello"
```

Replacement: use `stream_filter_append()` or configure the option explicitly (from `UPGRADING`). The RFC adds that the default context can be changed with `stream_context_set_default()`, and that the option is silently ignored by PHP versions before 8.6.

```php
<?php
$filters = implode('|', array_fill(0, 17, 'string.rot13'));
$url = "php://filter/$filters/resource=data://text/plain,hello";

// Configure the limit explicitly ...
$context = stream_context_create(['filter' => ['max_filter_count' => 32]]);
var_dump(file_get_contents($url, false, $context));

// ... or attach the filters with stream_filter_append().
$stream = fopen('data://text/plain,hello', 'r');
for ($i = 0; $i < 17; $i++) {
    stream_filter_append($stream, 'string.rot13');
}
var_dump(stream_get_contents($stream));
```

Output on PHP 8.6.0:

```text
string(5) "uryyb"
string(5) "uryyb"
```

Once the option is set, exceeding the configured limit makes the stream fail to open (a warning and `false`) instead of raising the deprecation:

```php
<?php
$context = stream_context_create(['filter' => ['max_filter_count' => 1]]);
$url = 'php://filter/string.toupper|string.rot13/resource=data://text/plain,hello';

var_dump(file_get_contents($url, false, $context));
```

Output on PHP 8.6.0:

```text
Warning: file_get_contents(): Failed to open stream: too many filters in Standard input code on line 5
bool(false)
```

Removal: the RFC's version plan is "PHP 8.6: deprecation warning when using more than 16 filters, error when stream context option `filter.max_filter_count` is set" and "PHP 8.7: error as described in PHP RFC: Stream Error Handling Improvements".

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L663-L666 | RFC: https://wiki.php.net/rfc/limit-maximum-number-of-filter-chains

### array_walk() and array_walk_recursive() with an object

Deprecated: passing an object to `array_walk()` or `array_walk_recursive()`.

```php
<?php
$object = new stdClass;
$object->a = 1;
$object->b = [2, 3];

array_walk($object, function ($value, $key) { echo "array_walk: $key\n"; });
array_walk_recursive($object, function ($value, $key) { echo "array_walk_recursive: $key\n"; });
```

Output on PHP 8.6.0:

```text
Deprecated: array_walk(): Passing an object for argument #1 $array to array_walk() is deprecated, call get_object_vars() first instead in Standard input code on line 6
array_walk: a
array_walk: b

Deprecated: array_walk_recursive(): Passing an object for argument #1 $array to array_walk_recursive() is deprecated, call get_object_vars() first instead in Standard input code on line 7
array_walk_recursive: a
array_walk_recursive: 0
array_walk_recursive: 1
```

Replacement: use `get_object_vars()` on the object instead (from `UPGRADING`).

```php
<?php
$object = new stdClass;
$object->a = 1;
$object->b = [2, 3];

$array = get_object_vars($object);
array_walk($array, function ($value, $key) { echo "array_walk: $key\n"; });
array_walk_recursive($array, function ($value, $key) { echo "array_walk_recursive: $key\n"; });
```

Output on PHP 8.6.0:

```text
array_walk: a
array_walk: b
array_walk_recursive: a
array_walk_recursive: 0
array_walk_recursive: 1
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L667-L669 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_array_parameter_of_array_walk_and_array_walk_recursive

### http_build_query() with objects

Deprecated: passing an object as the `$data` argument to `http_build_query()`. The interpretation of object values within `$data` as arrays is also deprecated.

```php
<?php
$object = new stdClass;
$object->a = 1;
var_dump(http_build_query($object));

$nested = new stdClass;
$nested->b = 2;
var_dump(http_build_query(['a' => 1, 'nested' => $nested]));
```

Output on PHP 8.6.0:

```text
Deprecated: http_build_query(): Passing an object for argument #1 $data to http_build_query() is deprecated, call get_object_vars() first instead in Standard input code on line 4
string(3) "a=1"

Deprecated: http_build_query(): object values within argument #1 $data to http_build_query() being interpreted as arrays is deprecated, instead the $data argument should be preprocessed with get_object_vars() in Standard input code on line 8
string(19) "a=1&nested%5Bb%5D=2"
```

Replacement: convert objects to arrays with `get_object_vars()` before calling the function (from `UPGRADING`). For nested objects the RFC provides the recursive helper used below.

```php
<?php
// Helper given in the RFC
function convert_obj_to_arr_rec(mixed $v)
{
    if (is_array($v)) {
        return array_map(convert_obj_to_arr_rec(...), $v);
    } else if (is_object($v)) {
        return array_map(convert_obj_to_arr_rec(...), get_object_vars($v));
    }
    return $v;
}

$object = new stdClass;
$object->a = 1;
var_dump(http_build_query(get_object_vars($object)));

$nested = new stdClass;
$nested->b = 2;
var_dump(http_build_query(convert_obj_to_arr_rec(['a' => 1, 'nested' => $nested])));
```

Output on PHP 8.6.0:

```text
string(3) "a=1"
string(19) "a=1&nested%5Bb%5D=2"
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L670-L674 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_data_parameter_of_http_build_query

### is_double()

Deprecated: the `is_double()` function.

Replacement: `is_float()` (from `UPGRADING`).

```php
<?php
var_dump(is_double(1.5));

// Replacement named by UPGRADING
var_dump(is_float(1.5));
```

Output on PHP 8.6.0:

```text
Deprecated: Function is_double() is deprecated since 8.6, use is_float() instead in Standard input code on line 2
bool(true)
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L675-L676 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_double

### is_long() and is_integer()

Deprecated: the `is_long()` and `is_integer()` functions.

Replacement: `is_int()` (from `UPGRADING`).

```php
<?php
var_dump(is_long(1));
var_dump(is_integer(1));

// Replacement named by UPGRADING
var_dump(is_int(1));
```

Output on PHP 8.6.0:

```text
Deprecated: Function is_long() is deprecated since 8.6, use is_int() instead in Standard input code on line 2
bool(true)

Deprecated: Function is_integer() is deprecated since 8.6, use is_int() instead in Standard input code on line 3
bool(true)
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L677-L680 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_integer and https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_long

### doubleval()

Deprecated: the `doubleval()` function.

Replacement: `floatval()` (from `UPGRADING`).

```php
<?php
var_dump(doubleval('1.5'));

// Replacement named by UPGRADING
var_dump(floatval('1.5'));
```

Output on PHP 8.6.0:

```text
Deprecated: Function doubleval() is deprecated since 8.6, use floatval() instead in Standard input code on line 2
float(1.5)
float(1.5)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L681-L682 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_doubleval

### strcoll()

Deprecated: the `strcoll()` function.

```php
<?php
var_dump(strcoll('a', 'b'));
```

Output on PHP 8.6.0:

```text
Deprecated: Function strcoll() is deprecated since 8.6, use Collator::compare() instead in Standard input code on line 2
int(-1)
```

Replacement: `Collator::compare()` (from `UPGRADING`); it is part of the intl extension.

```php
<?php
// Replacement named by UPGRADING (requires ext/intl)
$collator = new Collator('en_US');
var_dump($collator->compare('a', 'b'));
```

Output on PHP 8.6.0:

```text
int(-1)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L683-L684 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_strcoll

### SORT_LOCALE_STRING

Deprecated: the `SORT_LOCALE_STRING` constant for the family of sort functions.

```php
<?php
$values = ['b', 'a'];
sort($values, SORT_LOCALE_STRING);
echo implode(',', $values), "\n";
```

Output on PHP 8.6.0:

```text
Deprecated: Constant SORT_LOCALE_STRING is deprecated since 8.6, use one of the Collator::*sort*() methods instead in Standard input code on line 3
a,b
```

Replacement: one of `Collator::sort()`, `Collator::asort()` or `Collator::sortWithSortKeys()` (from `UPGRADING`); they are part of the intl extension.

```php
<?php
// Replacements named by UPGRADING (require ext/intl)
$collator = new Collator('en_US');

$values = ['b', 'a'];
$collator->sort($values);
echo implode(',', $values), "\n";

$values = ['x' => 'b', 'y' => 'a'];
$collator->asort($values);
echo implode(',', array_keys($values)), "\n";

$values = ['b', 'a'];
$collator->sortWithSortKeys($values);
echo implode(',', $values), "\n";
```

Output on PHP 8.6.0:

```text
a,b
y,x
a,b
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L685-L690 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_sort_locale_string_flag_for_sort_functions

## Zlib

### Object as parameters of the zlib.deflate and zlib.inflate stream filters

Deprecated: passing an object for the zlib deflate and inflate stream filter parameters.

```php
<?php
$stream = fopen('php://memory', 'w+');

$parameters = new stdClass;
$parameters->level = 6;
stream_filter_append($stream, 'zlib.deflate', STREAM_FILTER_WRITE, $parameters);

$parameters = new stdClass;
$parameters->window = 15;
stream_filter_append($stream, 'zlib.inflate', STREAM_FILTER_READ, $parameters);
```

Output on PHP 8.6.0:

```text
Deprecated: stream_filter_append(): Passing an object for filter parameters for zlib.deflate is deprecated, call get_object_vars() first instead in Standard input code on line 6

Deprecated: stream_filter_append(): Passing an object for filter parameters for zlib.inflate is deprecated, call get_object_vars() first instead in Standard input code on line 10
```

Replacement: use `get_object_vars()` on the object instead (from `UPGRADING`).

```php
<?php
$stream = fopen('php://memory', 'w+');

$parameters = new stdClass;
$parameters->level = 6;
$filter = stream_filter_append($stream, 'zlib.deflate', STREAM_FILTER_WRITE, get_object_vars($parameters));

var_dump(is_resource($filter));
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L693-L695 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_as_parameters_to_the_zlibinflate_and_zlibdeflate_stream_filters

### deflate_init() and inflate_init() with an object as $options

Deprecated: passing an object as the options argument to `deflate_init()` and `inflate_init()`.

```php
<?php
$options = new stdClass;
$options->level = 6;

deflate_init(ZLIB_ENCODING_DEFLATE, $options);
inflate_init(ZLIB_ENCODING_DEFLATE, new stdClass);
```

Output on PHP 8.6.0:

```text
Deprecated: deflate_init(): Passing an object for argument #2 $option to deflate_init() is deprecated, call get_object_vars() first instead in Standard input code on line 5

Deprecated: inflate_init(): Passing an object for argument #2 $option to inflate_init() is deprecated, call get_object_vars() first instead in Standard input code on line 6
```

Replacement: use `get_object_vars()` on the object instead (from `UPGRADING`).

```php
<?php
$options = new stdClass;
$options->level = 6;

var_dump(deflate_init(ZLIB_ENCODING_DEFLATE, get_object_vars($options)) instanceof DeflateContext);
```

Output on PHP 8.6.0:

```text
bool(true)
```

Removal: proposed for PHP 9; the RFC states that removal happens no earlier than PHP 9.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L696-L698 | RFC: https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_options_parameter_of_deflate_init_and_inflate_init
