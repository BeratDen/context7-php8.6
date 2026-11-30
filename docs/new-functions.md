# New functions and methods in PHP 8.6.0

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This file covers section 6, "New Functions", of the `UPGRADING` file at the tag, in the order `UPGRADING` uses. Each signature block is copied from the stub file named above it; a signature block is a declaration, not a runnable example.

Every example was executed on PHP 8.6.0 and is followed by the output of that run. Scripts were passed to `php` on standard input, so messages name the file `Standard input code`. An example that could not be executed is marked `Not executed` and has no output block.

## GMP

### `gmp_powm_sec()`

`gmp_powm_sec()` raises `$num` to the power `$exponent` modulo `$modulus`, like `gmp_powm()`, but is "side-channel quiet". `$exponent` must be greater than 0 and `$modulus` must be odd; otherwise a `ValueError` is thrown, and a modulus of zero throws `DivisionByZeroError`. The function needs GNU MP 5.0.0 or later and is not available on the official Windows builds, which use MPIR. The stub declares it under `#ifdef HAVE___GMPZ_POWM_SEC`.

Signature (`ext/gmp/gmp.stub.php`):

```php
function gmp_powm_sec(GMP|int|string $num, GMP|int|string $exponent, GMP|int|string $modulus): GMP {}
```

Requires the `gmp` extension.

```php
<?php
// 4 ** 13 mod 497
$result = gmp_powm_sec(4, 13, 497);
var_dump(gmp_strval($result));

// Same result as gmp_powm(), computed without data-dependent timing.
var_dump($result == gmp_powm(4, 13, 497));

// GMP objects and numeric strings are accepted as well.
var_dump(gmp_strval(gmp_powm_sec(gmp_init(7), '3', gmp_init(13))));

foreach ([[4, 0, 497], [4, 13, 496], [4, 13, 0]] as [$num, $exponent, $modulus]) {
    try {
        gmp_powm_sec($num, $exponent, $modulus);
    } catch (Throwable $e) {
        echo $e::class, ': ', $e->getMessage(), "\n";
    }
}
```

```text
string(3) "445"
bool(true)
string(1) "5"
ValueError: gmp_powm_sec(): Argument #2 ($exponent) must be greater than 0
ValueError: gmp_powm_sec(): Argument #3 ($modulus) must be odd
DivisionByZeroError: gmp_powm_sec(): Argument #3 ($modulus) Modulo by zero
```

Source: [UPGRADING L797-L797](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L797-L797), [UPGRADING L395-L397](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L395-L397)

### `gmp_prevprime()`

`gmp_prevprime()` returns the largest prime smaller than `$num`. The optional by-reference parameter `$definitely_prime` is set to `true` when the result is definitely prime and to `false` when it is only probably prime. A `ValueError` is thrown when no such prime exists. The function exists only when PHP is built against GNU MP 6.3.0 or later (`#ifdef HAVE___GMPZ_PREVPRIME` in the stub) and is not available on the official Windows builds, which use MPIR.

Signature (`ext/gmp/gmp.stub.php`):

```php
/** @param bool $definitely_prime */
function gmp_prevprime(GMP|int|string $num, &$definitely_prime = null): GMP {}
```

Requires the `gmp` extension built against GNU MP 6.3.0 or later.

```php
<?php
var_dump(gmp_strval(gmp_prevprime(10000)));
var_dump(gmp_strval(gmp_prevprime(3)));

// The optional by-reference argument reports whether the result is proven prime.
$previous = gmp_prevprime(100, $definitelyPrime);
var_dump(gmp_strval($previous), $definitelyPrime);

// For a large number the result may only be a probable prime.
$large = gmp_prevprime(gmp_pow(10, 80), $definitelyPrime);
var_dump(gmp_strval($large));
var_dump($definitelyPrime === (gmp_prob_prime($large) === 2));

// There is no prime below 2.
try {
    gmp_prevprime(2);
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(4) "9973"
string(1) "2"
string(2) "97"
bool(true)
string(80) "99999999999999999999999999999999999999999999999999999999999999999999999999999989"
bool(true)
ValueError: gmp_prevprime(): Argument #1 ($num) must be greater than 2
```

Source: [UPGRADING L798-L798](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L798-L798), [UPGRADING L398-L403](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L398-L403)

## Intl

### `grapheme_strrev()`

`grapheme_strrev()` reverses a string by grapheme clusters instead of bytes. A base character followed by combining marks, or an emoji sequence joined with zero-width joiners, stays one unit and keeps its internal order, where `strrev()` would break the UTF-8 sequence. It returns the reversed string, or `false` on failure.

Signature (`ext/intl/php_intl.stub.php`):

```php
function grapheme_strrev(string $string): string|false {}
```

Requires the `intl` extension.

```php
<?php
var_dump(grapheme_strrev('abc'));

// "e" followed by U+0301 COMBINING ACUTE ACCENT is one grapheme cluster.
$word = "cafe\u{0301}";
var_dump(bin2hex(grapheme_strrev($word)));
var_dump(bin2hex(strrev($word)));          // byte-wise: splits the UTF-8 sequence

// A family emoji built from three code points joined by U+200D stays intact.
$family = "\u{1F468}\u{200D}\u{1F469}\u{200D}\u{1F467}";
var_dump(grapheme_strrev("a{$family}b") === "b{$family}a");

var_dump(grapheme_strrev(''));
```

```text
string(3) "cba"
string(12) "65cc81666163"
string(12) "81cc65666163"
bool(true)
string(0) ""
```

Source: [UPGRADING L801-L802](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L801-L802), RFC: <https://wiki.php.net/rfc/grapheme_strrev>

### `IntlDatePatternGenerator::getSkeleton()`

`IntlDatePatternGenerator::getSkeleton()` is a static method that returns the unique skeleton of a date/time pattern: the pattern fields without literals, in canonical order and with their field widths kept. It returns `false` on failure.

Signature (`ext/intl/dateformat/datepatterngenerator.stub.php`):

```php
public static function getSkeleton(string $pattern): string|false {}
```

Requires the `intl` extension.

```php
<?php
var_dump(IntlDatePatternGenerator::getSkeleton('dd/MMM'));
var_dump(IntlDatePatternGenerator::getSkeleton("'at' HH:mm"));
var_dump(IntlDatePatternGenerator::getSkeleton('yyyy-MM-dd'));
var_dump(IntlDatePatternGenerator::getSkeleton('HH:mm:ss zzz dd/MM/y'));
var_dump(IntlDatePatternGenerator::getSkeleton(''));
```

```text
string(5) "MMMdd"
string(4) "HHmm"
string(8) "yyyyMMdd"
string(14) "yMMddHHmmsszzz"
string(0) ""
```

Source: [UPGRADING L803-L803](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L803-L803), [UPGRADING L406-L408](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L406-L408)

### `IntlDatePatternGenerator::getBaseSkeleton()`

`IntlDatePatternGenerator::getBaseSkeleton()` is a static method that returns the base skeleton of a date/time pattern. It normalizes some field widths, such as numeric month and day widths, while retaining distinctions in textual fields: `M` and `MM` share the base skeleton `M`, but `MMM` and `MMMMM` remain distinct. It returns `false` on failure.

Signature (`ext/intl/dateformat/datepatterngenerator.stub.php`):

```php
public static function getBaseSkeleton(string $pattern): string|false {}
```

Requires the `intl` extension.

```php
<?php
var_dump(IntlDatePatternGenerator::getBaseSkeleton('dd/MMM'));
var_dump(IntlDatePatternGenerator::getBaseSkeleton("'at' HH:mm"));
var_dump(IntlDatePatternGenerator::getBaseSkeleton('yyyy-MM-dd'));
var_dump(IntlDatePatternGenerator::getBaseSkeleton('HH:mm:ss zzz dd/MM/y'));

// Numeric month, day and year widths are normalized.
var_dump(IntlDatePatternGenerator::getBaseSkeleton('d M y') === IntlDatePatternGenerator::getBaseSkeleton('dd.MM.yyyy'));

// Textual month widths retain distinctions that numeric widths do not.
foreach (['M', 'MM', 'MMM', 'MMMMM'] as $pattern) {
    printf("%s => %s\n", $pattern, IntlDatePatternGenerator::getBaseSkeleton($pattern));
}
```

```text
string(4) "MMMd"
string(2) "Hm"
string(3) "yMd"
string(7) "yMdHmsz"
bool(true)
M => M
MM => M
MMM => MMM
MMMMM => MMMMM
```

Source: [UPGRADING L804-L804](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L804-L804), [UPGRADING L406-L408](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L406-L408)

### `Locale::getDisplayKeyword()` and `Locale::getDisplayKeywordValue()`

`Locale::getDisplayKeyword()` returns the localised name of a locale keyword (for example `calendar`). `Locale::getDisplayKeywordValue()` returns the localised name of the value that `$locale` assigns to `$keyword`. `$displayLocale` selects the language of the result; with `null` the current default locale is used. Both expose the ICU functions `uloc_getDisplayKeyword()` and `uloc_getDisplayKeywordValue()` and return `false` on failure. The procedural aliases are `locale_get_display_keyword()` and `locale_get_display_keyword_value()`.

Signatures (`ext/intl/locale/locale.stub.php`, `ext/intl/php_intl.stub.php`):

```php
public static function getDisplayKeyword(string $keyword, ?string $displayLocale = null): string|false {}
public static function getDisplayKeywordValue(string $locale, string $keyword, ?string $displayLocale = null): string|false {}

function locale_get_display_keyword(string $keyword, ?string $displayLocale = null): string|false {}
function locale_get_display_keyword_value(string $locale, string $keyword, ?string $displayLocale = null): string|false {}
```

Requires the `intl` extension (ICU 76.1 in the run below; the wording comes from ICU's locale data).

```php
<?php
// Localised name of a Unicode locale keyword.
var_dump(Locale::getDisplayKeyword('calendar', 'en'));
var_dump(Locale::getDisplayKeyword('calendar', 'fr'));
var_dump(Locale::getDisplayKeyword('collation', 'de'));

// Localised name of the value that a locale assigns to a keyword.
var_dump(Locale::getDisplayKeywordValue('en_US@calendar=gregorian', 'calendar', 'en'));
var_dump(Locale::getDisplayKeywordValue('de_DE@collation=phonebook', 'collation', 'fr'));
var_dump(Locale::getDisplayKeywordValue('ja_JP@calendar=japanese', 'calendar', 'de'));

// Procedural aliases.
var_dump(locale_get_display_keyword('numbers', 'en'));
var_dump(locale_get_display_keyword_value('ar@numbers=latn', 'numbers', 'en'));

// A keyword that the locale does not set yields an empty string.
var_dump(Locale::getDisplayKeywordValue('en_US', 'calendar', 'en'));
```

```text
string(8) "Calendar"
string(10) "calendrier"
string(10) "Sortierung"
string(18) "Gregorian Calendar"
string(21) "ordre de l’annuaire"
string(20) "Japanischer Kalender"
string(7) "Numbers"
string(14) "Western Digits"
string(0) ""
```

Source: [UPGRADING L805-L806](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L805-L806), [UPGRADING L409-L412](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L409-L412), RFC: <https://wiki.php.net/rfc/getdisplaykeyword_and_getdisplaykeywordvalue>

### `Spoofchecker::areBidiConfusable()`

`areBidiConfusable()` tells whether two strings are confusable when displayed in the text direction `$direction`, which must be `Spoofchecker::LTR` or `Spoofchecker::RTL`; any other value throws `ValueError`. The optional by-reference parameter `$errorCode` receives the kind of confusability found. The method is declared only when PHP is built against ICU 74 or later. `UPGRADING` spells the class `SpoofChecker`; the stub declares `Spoofchecker`.

Signature (`ext/intl/spoofchecker/spoofchecker.stub.php`):

```php
/** @param int $errorCode */
public function areBidiConfusable(int $direction, string $string1, string $string2, &$errorCode = null): bool {}
```

Requires the `intl` extension with ICU 74 or later.

```php
<?php
$checker = new Spoofchecker();

// "A1" + HEBREW LETTER ALEF and "A" + ALEF + "1" are displayed identically in
// a left-to-right context, but not in a right-to-left one.
$first = "A1\u{05D0}";
$second = "A\u{05D0}1";

var_dump($checker->areBidiConfusable(Spoofchecker::LTR, $first, $second));
var_dump($checker->areBidiConfusable(Spoofchecker::RTL, $first, $second));

// areConfusable() ignores the text direction and misses this pair.
var_dump($checker->areConfusable($first, $second));

// The optional by-reference argument receives the kind of confusability found.
$checker->areBidiConfusable(Spoofchecker::LTR, $first, $second, $errorCode);
var_dump($errorCode === Spoofchecker::MIXED_SCRIPT_CONFUSABLE);

var_dump(Spoofchecker::LTR, Spoofchecker::RTL);

try {
    $checker->areBidiConfusable(5, 'a', 'a');
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
bool(true)
bool(false)
bool(false)
bool(true)
int(0)
int(1)
ValueError: Spoofchecker::areBidiConfusable(): Argument #1 ($direction) must be either Spoofchecker::LTR or Spoofchecker::RTL
```

Source: [UPGRADING L807-L807](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L807-L807), [UPGRADING L423-L426](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L423-L426)

### `Spoofchecker::getBidiSkeleton()`

`getBidiSkeleton()` returns the confusable skeleton of `$string` for the text direction `$direction` (`Spoofchecker::LTR` or `Spoofchecker::RTL`). Two strings are confusable in that direction when their bidi skeletons are equal. It returns `false` for ill-formed UTF-8 and throws `ValueError` for an unknown direction. The method is declared only when PHP is built against ICU 74 or later.

Signature (`ext/intl/spoofchecker/spoofchecker.stub.php`):

```php
public function getBidiSkeleton(int $direction, string $string): string|false {}
```

Requires the `intl` extension with ICU 74 or later.

```php
<?php
$checker = new Spoofchecker();

$first = "A1\u{05D0}";       // "A1" + HEBREW LETTER ALEF
$second = "A\u{05D0}1";      // "A" + ALEF + "1"

// Two strings are bidi-confusable in a direction when their bidi skeletons are equal.
var_dump($checker->getBidiSkeleton(Spoofchecker::LTR, $first) === $checker->getBidiSkeleton(Spoofchecker::LTR, $second));
var_dump($checker->getBidiSkeleton(Spoofchecker::RTL, $first) === $checker->getBidiSkeleton(Spoofchecker::RTL, $second));

var_dump($checker->getBidiSkeleton(Spoofchecker::LTR, 'abc'));

// Ill-formed UTF-8 returns false.
var_dump($checker->getBidiSkeleton(Spoofchecker::LTR, "\x80"));

try {
    $checker->getBidiSkeleton(5, 'a');
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
bool(true)
bool(false)
string(3) "abc"
bool(false)
ValueError: Spoofchecker::getBidiSkeleton(): Argument #1 ($direction) must be either Spoofchecker::LTR or Spoofchecker::RTL
```

Source: [UPGRADING L808-L808](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L808-L808), [UPGRADING L427-L428](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L427-L428)

### `Spoofchecker::getSkeleton()`

`getSkeleton()` returns the confusable skeleton of a string. Strings that are confusable with each other have the same skeleton, which allows storing skeletons and comparing them later instead of comparing every pair of strings. It returns `false` for ill-formed UTF-8.

Signature (`ext/intl/spoofchecker/spoofchecker.stub.php`):

```php
public function getSkeleton(string $string): string|false {}
```

Requires the `intl` extension.

```php
<?php
$checker = new Spoofchecker();

var_dump($checker->getSkeleton('abc'));

// CYRILLIC SMALL LETTER ES (U+0441) is confusable with Latin "c": same skeleton.
$latin = 'c';
$cyrillic = "\u{0441}";
var_dump($checker->getSkeleton($latin) === $checker->getSkeleton($cyrillic));

// Skeletons can be stored and compared later, e.g. to detect look-alike user names.
$taken = [$checker->getSkeleton('paypal') => 'paypal'];
$candidate = "p\u{0430}yp\u{0430}l";          // with two CYRILLIC SMALL LETTER A
var_dump($taken[$checker->getSkeleton($candidate)] ?? null);

// LATIN SMALL LIGATURE FI expands to two letters.
var_dump($checker->getSkeleton("\u{FB01}"));

// Ill-formed UTF-8 returns false.
var_dump($checker->getSkeleton("\x80"));
```

```text
string(3) "abc"
bool(true)
string(6) "paypal"
string(2) "fi"
bool(false)
```

Source: [UPGRADING L809-L809](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L809-L809), [UPGRADING L429-L430](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L429-L430)

## MySQLi

### `mysqli::quote_string()` and `mysqli_quote_string()`

`mysqli::quote_string()` escapes a string for use in an SQL statement and wraps the result in single quotation marks, so the return value is a complete SQL string literal. The RFC specifies that the input is escaped just like `mysqli::real_escape_string()` does and presents the method as the mysqli counterpart of `PDO::quote()`; it is meant for strings only. `mysqli_quote_string()` is the procedural form.

Signatures (`ext/mysqli/mysqli.stub.php`):

```php
public function quote_string(string $string): string {}

function mysqli_quote_string(mysqli $mysql, string $string): string {}
```

The php-src test `ext/mysqli/tests/mysqli_quote_string.phpt` expects `'\''` for a string holding one single quote, and `''''` when the SQL mode `NO_BACKSLASH_ESCAPES` is active.

> Not executed: needs a running MySQL server.

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$mysqli = new mysqli('localhost', 'user', 'password', 'database');

// Object-oriented and procedural form.
echo $mysqli->quote_string("Don't!"), "\n";
echo mysqli_quote_string($mysqli, '" OR 1=1 -- foo'), "\n";

// The result already includes the quotes, so it is placed in the SQL as is.
$value = $mysqli->quote_string('" OR 1=1 -- foo');
$result = $mysqli->query("SELECT $value AS test");
echo $result->fetch_column(), "\n";
```

Source: [UPGRADING L812-L813](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L812-L813), RFC: <https://wiki.php.net/rfc/mysqli_quote_string>

## Reflection

### `ReflectionConstant::inNamespace()`

`ReflectionConstant::inNamespace()` tells whether a global constant is declared inside a namespace. It complements `ReflectionConstant::getNamespaceName()` and `getShortName()`, in the same way as the methods of the same name on `ReflectionClass` and `ReflectionFunction`.

Signature (`ext/reflection/php_reflection.stub.php`):

```php
public function inNamespace(): bool {}
```

```php
<?php
namespace App\Config {
    const TIMEOUT = 30;
}

namespace {
    const GLOBAL_LIMIT = 5;

    foreach (['App\Config\TIMEOUT', 'GLOBAL_LIMIT', 'PHP_VERSION'] as $name) {
        $constant = new ReflectionConstant($name);
        echo $name, ': ';
        var_dump($constant->inNamespace());
    }

    $constant = new ReflectionConstant('App\Config\TIMEOUT');
    var_dump($constant->getNamespaceName(), $constant->getShortName());
}
```

```text
App\Config\TIMEOUT: bool(true)
GLOBAL_LIMIT: bool(false)
PHP_VERSION: bool(false)
string(10) "App\Config"
string(7) "TIMEOUT"
```

Source: [UPGRADING L816-L816](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L816-L816)

### `ReflectionProperty::isReadable()` and `ReflectionProperty::isWritable()`

`isReadable()` and `isWritable()` report whether a property can be read or written from a given scope, taking visibility, asymmetric visibility, `readonly`, property hooks and the magic methods `__get()`, `__isset()` and `__set()` into account. `$scope` is a class name, or `null` for the global scope. `$object` is optional: without it only the declaration is considered; with it the state of that object counts as well, for example whether a readonly property is already initialised. The RFC notes that a positive answer is no guarantee that the access succeeds, because a hook or magic method may still throw.

Signatures (`ext/reflection/php_reflection.stub.php`):

```php
public function isReadable(?string $scope, ?object $object = null): bool {}

public function isWritable(?string $scope, ?object $object = null): bool {}
```

```php
<?php
class Account
{
    public string $name = 'main';
    public private(set) int $balance = 0;
    public readonly string $id;
    protected string $secret = 'x';
    public int $doubled { get => $this->balance * 2; }

    public function __construct()
    {
        $this->id = 'acc-1';
    }
}

function report(string $property, ?string $scope, ?object $object = null): void
{
    $r = new ReflectionProperty(Account::class, $property);
    printf("%-8s scope=%-7s object=%-3s readable=%-5s writable=%s\n",
        $property,
        $scope ?? 'global',
        $object ? 'yes' : 'no',
        var_export($r->isReadable($scope, $object), true),
        var_export($r->isWritable($scope, $object), true));
}

report('name', null);
report('balance', null);                  // private(set): not writable from the global scope
report('balance', Account::class);
report('secret', null);
report('secret', Account::class);
report('doubled', null);                  // virtual property with only a get hook
report('id', Account::class);             // static view: readonly is not checked without an object
report('id', Account::class, new Account()); // already initialised on this object
```

```text
name     scope=global  object=no  readable=true  writable=true
balance  scope=global  object=no  readable=true  writable=false
balance  scope=Account object=no  readable=true  writable=true
secret   scope=global  object=no  readable=false writable=false
secret   scope=Account object=no  readable=true  writable=true
doubled  scope=global  object=no  readable=true  writable=false
id       scope=Account object=no  readable=true  writable=true
id       scope=Account object=yes readable=true  writable=false
```

Source: [UPGRADING L817-L818](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L817-L818), RFC: <https://wiki.php.net/rfc/isreadable-iswriteable>

### `ReflectionParameter::getDocComment()`

Function and method parameters can carry their own doc comment, and `ReflectionParameter::getDocComment()` returns it. The comment may stand before the parameter or anywhere up to the comma that ends it. The method returns `false` when the parameter has no doc comment.

Signature (`ext/reflection/php_reflection.stub.php`):

```php
public function getDocComment(): string|false {}
```

```php
<?php
/** Search for entries matching the query */
function search(
    /** Terms to search for */
    string $query,
    int $limit = 10 /** Maximum number of entries returned */,
    bool $exact = false,
) {
    return [];
}

foreach (new ReflectionFunction('search')->getParameters() as $parameter) {
    echo $parameter->name, ': ';
    var_dump($parameter->getDocComment());
}
```

```text
query: string(26) "/** Terms to search for */"
limit: string(41) "/** Maximum number of entries returned */"
exact: bool(false)
```

Source: [UPGRADING L819-L820](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L819-L820), RFC: <https://wiki.php.net/rfc/parameter-doccomments>

### `ReflectionAttribute::inNamespace()`, `ReflectionAttribute::getNamespaceName()` and `ReflectionAttribute::getShortName()`

Three methods split the name of an attribute as written in the source. `inNamespace()` tells whether the attribute name is namespaced, `getNamespaceName()` returns the namespace part (an empty string for a global name) and `getShortName()` returns the name without the namespace. They work on the resolved name, so the attribute class does not have to exist.

Signatures (`ext/reflection/php_reflection.stub.php`):

```php
public function inNamespace(): bool {}

public function getNamespaceName(): string {}

public function getShortName(): string {}
```

```php
<?php
namespace App\Http {
    #[\Attribute]
    final class Route
    {
        public function __construct(public string $path = '/') {}
    }

    #[Route('/home')]
    #[\Deprecated]
    #[NotDeclared]
    function home(): void {}
}

namespace {
    foreach (new ReflectionFunction('App\Http\home')->getAttributes() as $attribute) {
        printf("%-22s inNamespace=%-5s namespace=%-10s short=%s\n",
            $attribute->getName(),
            var_export($attribute->inNamespace(), true),
            var_export($attribute->getNamespaceName(), true),
            $attribute->getShortName());
    }
}
```

```text
App\Http\Route         inNamespace=true  namespace='App\\Http' short=Route
Deprecated             inNamespace=false namespace=''         short=Deprecated
App\Http\NotDeclared   inNamespace=true  namespace='App\\Http' short=NotDeclared
```

Source: [UPGRADING L821-L823](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L821-L823)

## SNMP

### `snmp_init_mib()`

`snmp_init_mib()` re-initialises the MIB tree of the Net-SNMP library and sets the directories that are searched when MIBs are loaded automatically. `$mibdirs` is a list of directories separated by colons. The function returns nothing.

Signature (`ext/snmp/snmp.stub.php`):

```php
function snmp_init_mib(?string $mibdirs): void {}
```

Requires the `snmp` extension.

```php
<?php
// Reset the MIB tree; MIBs are then auto-loaded from this directory.
var_dump(snmp_init_mib('/usr/share/snmp/mibs'));

// Several directories are given as a colon-separated list.
snmp_init_mib('/usr/share/snmp/mibs:/tmp');
echo "MIB tree reset\n";
```

```text
NULL
MIB tree reset
```

The RFC shows `snmp_init_mib()` without an argument to return to the default directories. The stub declares the parameter as a required nullable string, while `ext/snmp/snmp.c` parses it as optional and passes `ZSTR_VAL(mibdirs)` to the library without a null check. In the PHP 8.6.0 build used for these examples, `snmp_init_mib()` and `snmp_init_mib(null)` both ended the process with a segmentation fault (exit status 139).

Source: [UPGRADING L826-L826](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L826-L826), [UPGRADING L473-L475](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L473-L475), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#allow_the_snmp_mib_to_be_reset>

### `snmp_set_mib_option()`

`snmp_set_mib_option()` switches a MIB parsing option of the Net-SNMP library on or off. The option is a case of the enum `Snmp\Mib`: `AllowUnderscores`, `CommentTerm` or `Replace`. The function returns nothing; an argument that is not a `Snmp\Mib` case throws `TypeError`.

Signature (`ext/snmp/snmp.stub.php`):

```php
function snmp_set_mib_option(Snmp\Mib $option, bool $enable): void {}
```

Requires the `snmp` extension.

```php
<?php
// Accept MIB files whose symbols contain underscores.
var_dump(snmp_set_mib_option(Snmp\Mib::AllowUnderscores, true));
var_dump(snmp_set_mib_option(Snmp\Mib::AllowUnderscores, false));

foreach (Snmp\Mib::cases() as $option) {
    snmp_set_mib_option($option, false);
    echo $option->name, " disabled\n";
}

try {
    snmp_set_mib_option(1, true);
} catch (TypeError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
NULL
NULL
AllowUnderscores disabled
CommentTerm disabled
Replace disabled
snmp_set_mib_option(): Argument #1 ($option) must be of type Snmp\Mib, int given
```

Source: [UPGRADING L827-L827](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L827-L827), [UPGRADING L476-L482](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L476-L482), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#implement_more_mib_parsing_and_value_output_controls>

### `snmp_set_output_option()`

`snmp_set_output_option()` switches a boolean output option of the Net-SNMP library on or off for the procedural SNMP functions. The option is a case of the enum `Snmp\Output`: `NumericIndex`, `EnumPrint`, `EscapeQuotes`, `QuickPrint`, `NumericTimeticks`, `HexText`, `DontPrintUnits` or `ExtendedIndex`. The function returns nothing.

Signature (`ext/snmp/snmp.stub.php`):

```php
function snmp_set_output_option(Snmp\Output $option, bool $enable): void {}
```

Requires the `snmp` extension.

```php
<?php
// Print TimeTicks values as plain numbers and leave out units.
var_dump(snmp_set_output_option(Snmp\Output::NumericTimeticks, true));
var_dump(snmp_set_output_option(Snmp\Output::DontPrintUnits, true));

foreach (Snmp\Output::cases() as $option) {
    snmp_set_output_option($option, false);
    echo $option->name, " disabled\n";
}

try {
    snmp_set_output_option(1, true);
} catch (TypeError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
NULL
NULL
NumericIndex disabled
EnumPrint disabled
EscapeQuotes disabled
QuickPrint disabled
NumericTimeticks disabled
HexText disabled
DontPrintUnits disabled
ExtendedIndex disabled
snmp_set_output_option(): Argument #1 ($option) must be of type Snmp\Output, int given
```

Source: [UPGRADING L828-L828](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L828-L828), [UPGRADING L476-L482](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L476-L482), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#implement_more_mib_parsing_and_value_output_controls>

### `snmp_set_string_output_format()`

`snmp_set_string_output_format()` selects how string values are printed by the procedural SNMP functions. The format is a case of the enum `Snmp\StringOutput`: `Guess`, `Ascii` or `Hex`. The function returns nothing. The object-oriented counterpart is `SNMP::setStringOutputFormat()`.

Signature (`ext/snmp/snmp.stub.php`):

```php
function snmp_set_string_output_format(Snmp\StringOutput $format): void {}
```

Requires the `snmp` extension.

```php
<?php
var_dump(snmp_set_string_output_format(Snmp\StringOutput::Ascii));
var_dump(snmp_set_string_output_format(Snmp\StringOutput::Hex));
var_dump(snmp_set_string_output_format(Snmp\StringOutput::Guess));

try {
    snmp_set_string_output_format('ascii');
} catch (TypeError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
NULL
NULL
NULL
snmp_set_string_output_format(): Argument #1 ($format) must be of type Snmp\StringOutput, string given
```

Source: [UPGRADING L829-L829](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L829-L829), [UPGRADING L476-L482](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L476-L482), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#implement_more_mib_parsing_and_value_output_controls>

## Sodium

The Sodium functions below exist only when PHP is built against a libsodium that provides them: the stub declares the IPcrypt functions under `#ifdef crypto_ipcrypt_KEYBYTES`, the XOF functions under `#ifdef crypto_xof_shake128_STATEBYTES` and the KEM functions under `#ifdef crypto_kem_PUBLICKEYBYTES` and `#ifdef crypto_kem_mlkem768_PUBLICKEYBYTES`. The `NEWS` file names libsodium 1.0.21 for IPcrypt and XOF; `UPGRADING` names libsodium 1.0.22 for the KEM functions. None of the Sodium examples was executed; each one follows the php-src test named with it.

### `sodium_crypto_ipcrypt_keygen()`, `sodium_crypto_ipcrypt_encrypt()` and `sodium_crypto_ipcrypt_decrypt()`

These functions encrypt and decrypt an IP address with libsodium's IPcrypt construction in its deterministic variant: the same address and key always give the same result. `sodium_crypto_ipcrypt_keygen()` returns a random key of `SODIUM_CRYPTO_IPCRYPT_KEYBYTES` bytes. IPv4 and IPv6 addresses are accepted as strings. A key of the wrong length or a string that is not an IP address throws `SodiumException`.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_ipcrypt_keygen(): string {}

function sodium_crypto_ipcrypt_encrypt(string $ip, #[\SensitiveParameter] string $key): string {}

function sodium_crypto_ipcrypt_decrypt(string $encrypted_ip, #[\SensitiveParameter] string $key): string {}
```

The example follows `ext/sodium/tests/crypto_ipcrypt.phpt`, which expects the round trip to return `192.168.1.1` and `::1` and the invalid address to raise `sodium_crypto_ipcrypt_encrypt(): Argument #1 ($ip) must be a valid IP address`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$key = sodium_crypto_ipcrypt_keygen();
var_dump(strlen($key) === SODIUM_CRYPTO_IPCRYPT_KEYBYTES);

$encrypted = sodium_crypto_ipcrypt_encrypt('192.168.1.1', $key);
var_dump(sodium_crypto_ipcrypt_decrypt($encrypted, $key));

// Deterministic: the same address and key give the same result.
var_dump($encrypted === sodium_crypto_ipcrypt_encrypt('192.168.1.1', $key));

// IPv6 addresses are accepted as well.
var_dump(sodium_crypto_ipcrypt_decrypt(sodium_crypto_ipcrypt_encrypt('::1', $key), $key));

try {
    sodium_crypto_ipcrypt_encrypt('not_an_ip', $key);
} catch (SodiumException $e) {
    echo $e->getMessage(), "\n";
}
```

Source: [UPGRADING L832-L834](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L832-L834)

### `sodium_crypto_ipcrypt_nd_keygen()`, `sodium_crypto_ipcrypt_nd_encrypt()` and `sodium_crypto_ipcrypt_nd_decrypt()`

The `nd` variant of IPcrypt is non-deterministic: encrypting the same address twice gives two different ciphertexts. `sodium_crypto_ipcrypt_nd_encrypt()` returns the ciphertext hex-encoded, as a string of 2 × `SODIUM_CRYPTO_IPCRYPT_ND_OUTPUTBYTES` characters, and `sodium_crypto_ipcrypt_nd_decrypt()` takes that hexadecimal string and returns the address. The key has `SODIUM_CRYPTO_IPCRYPT_ND_KEYBYTES` bytes.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_ipcrypt_nd_keygen(): string {}

function sodium_crypto_ipcrypt_nd_encrypt(string $ip, #[\SensitiveParameter] string $key): string {}

function sodium_crypto_ipcrypt_nd_decrypt(string $ciphertext_hex, #[\SensitiveParameter] string $key): string {}
```

The example follows `ext/sodium/tests/crypto_ipcrypt_nd.phpt`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$key = sodium_crypto_ipcrypt_nd_keygen();
var_dump(strlen($key) === SODIUM_CRYPTO_IPCRYPT_ND_KEYBYTES);

// The ciphertext is the hex encoding of SODIUM_CRYPTO_IPCRYPT_ND_OUTPUTBYTES bytes.
$ciphertext = sodium_crypto_ipcrypt_nd_encrypt('192.168.1.1', $key);
var_dump(strlen($ciphertext) === SODIUM_CRYPTO_IPCRYPT_ND_OUTPUTBYTES * 2);
var_dump(sodium_crypto_ipcrypt_nd_decrypt($ciphertext, $key));

// Non-deterministic: encrypting the same address again gives another ciphertext.
var_dump($ciphertext !== sodium_crypto_ipcrypt_nd_encrypt('192.168.1.1', $key));
```

Source: [UPGRADING L835-L837](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L835-L837)

### `sodium_crypto_ipcrypt_ndx_keygen()`, `sodium_crypto_ipcrypt_ndx_encrypt()` and `sodium_crypto_ipcrypt_ndx_decrypt()`

The `ndx` variant is the extended non-deterministic variant of IPcrypt, with its own key size (`SODIUM_CRYPTO_IPCRYPT_NDX_KEYBYTES`) and output size (`SODIUM_CRYPTO_IPCRYPT_NDX_OUTPUTBYTES`). As with `nd`, the ciphertext is exchanged as a hexadecimal string and differs on every call.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_ipcrypt_ndx_keygen(): string {}

function sodium_crypto_ipcrypt_ndx_encrypt(string $ip, #[\SensitiveParameter] string $key): string {}

function sodium_crypto_ipcrypt_ndx_decrypt(string $ciphertext_hex, #[\SensitiveParameter] string $key): string {}
```

The example follows `ext/sodium/tests/crypto_ipcrypt_nd.phpt`, which covers both the `nd` and the `ndx` functions.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$key = sodium_crypto_ipcrypt_ndx_keygen();
var_dump(strlen($key) === SODIUM_CRYPTO_IPCRYPT_NDX_KEYBYTES);

// The ciphertext is the hex encoding of SODIUM_CRYPTO_IPCRYPT_NDX_OUTPUTBYTES bytes.
$ciphertext = sodium_crypto_ipcrypt_ndx_encrypt('10.0.0.1', $key);
var_dump(strlen($ciphertext) === SODIUM_CRYPTO_IPCRYPT_NDX_OUTPUTBYTES * 2);
var_dump(sodium_crypto_ipcrypt_ndx_decrypt($ciphertext, $key));

// Non-deterministic: encrypting the same address again gives another ciphertext.
var_dump($ciphertext !== sodium_crypto_ipcrypt_ndx_encrypt('10.0.0.1', $key));
```

Source: [UPGRADING L838-L840](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L838-L840)

### `sodium_crypto_ipcrypt_pfx_keygen()`, `sodium_crypto_ipcrypt_pfx_encrypt()` and `sodium_crypto_ipcrypt_pfx_decrypt()`

The `pfx` variant is the prefix-preserving variant of IPcrypt. It is deterministic, and the result is again an IP address of the same family: the php-src test checks that an encrypted IPv4 address validates as IPv4 and an encrypted IPv6 address as IPv6. The key has `SODIUM_CRYPTO_IPCRYPT_PFX_KEYBYTES` bytes.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_ipcrypt_pfx_keygen(): string {}

function sodium_crypto_ipcrypt_pfx_encrypt(string $ip, #[\SensitiveParameter] string $key): string {}

function sodium_crypto_ipcrypt_pfx_decrypt(string $encrypted_ip, #[\SensitiveParameter] string $key): string {}
```

The example follows `ext/sodium/tests/crypto_ipcrypt_pfx.phpt`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$key = sodium_crypto_ipcrypt_pfx_keygen();
var_dump(strlen($key) === SODIUM_CRYPTO_IPCRYPT_PFX_KEYBYTES);

// The result is again an IP address of the same family.
$encrypted = sodium_crypto_ipcrypt_pfx_encrypt('10.0.0.1', $key);
var_dump(filter_var($encrypted, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4) !== false);
var_dump(sodium_crypto_ipcrypt_pfx_decrypt($encrypted, $key));

// Deterministic: the same address and key give the same result.
var_dump($encrypted === sodium_crypto_ipcrypt_pfx_encrypt('10.0.0.1', $key));
```

Source: [UPGRADING L841-L843](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L841-L843)

### `sodium_bin2ip()` and `sodium_ip2bin()`

`sodium_ip2bin()` converts an IPv4 or IPv6 address string into the 16-byte binary form used by the IPcrypt API; an IPv4 address is stored as an IPv4-mapped IPv6 address. `sodium_bin2ip()` converts 16 bytes back into an address string. Invalid input throws `SodiumException`.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_bin2ip(string $bin): string {}

function sodium_ip2bin(string $ip): string {}
```

The example follows `ext/sodium/tests/sodium_bin2ip.phpt`, which expects `00000000000000000000ffffc0a80101` as the hexadecimal form of `192.168.1.1` and the message `sodium_bin2ip(): Argument #1 ($bin) must be 16 bytes long` for input of another length.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// Addresses are converted to a 16-byte binary string; IPv4 is stored IPv4-mapped.
$binary = sodium_ip2bin('192.168.1.1');
var_dump(strlen($binary), bin2hex($binary));
var_dump(sodium_bin2ip($binary));

var_dump(bin2hex(sodium_ip2bin('::1')));
var_dump(sodium_bin2ip(sodium_ip2bin('2001:db8::1')));

try {
    sodium_bin2ip('short');
} catch (SodiumException $e) {
    echo $e->getMessage(), "\n";
}
```

Source: [UPGRADING L844-L845](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L844-L845)

### `sodium_crypto_xof_shake128()`, `sodium_crypto_xof_shake128_init()`, `sodium_crypto_xof_shake128_update()` and `sodium_crypto_xof_shake128_squeeze()`

These functions expose libsodium's SHAKE128 XOF, whose output length is chosen by the caller through `$length`. `sodium_crypto_xof_shake128()` processes a message in one call. The streaming form creates a `SodiumCryptoXofShake128State` with `_init()`, absorbs data with `_update()` and produces output with `_squeeze()`, which can be called repeatedly to continue the output stream. `_init()` accepts an optional domain separation byte between `0x01` and `0x7f`. A length that is not greater than 0 or a domain outside that range throws `SodiumException`.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_xof_shake128(int $length, string $message): string {}

function sodium_crypto_xof_shake128_init(?int $domain = null): SodiumCryptoXofShake128State {}

function sodium_crypto_xof_shake128_update(SodiumCryptoXofShake128State $state, string $message): void {}

function sodium_crypto_xof_shake128_squeeze(SodiumCryptoXofShake128State $state, int $length): string {}
```

The example follows `ext/sodium/tests/crypto_xof_shake128.phpt`, which expects `5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc8` as the 32-byte output for the message `abc` and the same value from the streaming form.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// One-shot: 32 bytes of output for the message "abc".
$output = sodium_crypto_xof_shake128(32, 'abc');
var_dump(bin2hex($output));

// Streaming: absorb the message in parts, then squeeze any amount of output.
$state = sodium_crypto_xof_shake128_init();
sodium_crypto_xof_shake128_update($state, 'a');
sodium_crypto_xof_shake128_update($state, 'bc');
var_dump(sodium_crypto_xof_shake128_squeeze($state, 32) === $output);

// A domain separation byte (0x01 to 0x7f) gives an independent output.
$separated = sodium_crypto_xof_shake128_init(0x42);
sodium_crypto_xof_shake128_update($separated, 'abc');
var_dump(sodium_crypto_xof_shake128_squeeze($separated, 32) !== $output);
```

Source: [UPGRADING L846-L849](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L846-L849)

### `sodium_crypto_xof_shake256()`, `sodium_crypto_xof_shake256_init()`, `sodium_crypto_xof_shake256_update()` and `sodium_crypto_xof_shake256_squeeze()`

The SHAKE256 functions have the same shape as the SHAKE128 functions: a one-shot function and a streaming API of `_init()`, `_update()` and `_squeeze()` around a `SodiumCryptoXofShake256State` object, with an optional domain separation byte between `0x01` and `0x7f`.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_xof_shake256(int $length, string $message): string {}

function sodium_crypto_xof_shake256_init(?int $domain = null): SodiumCryptoXofShake256State {}

function sodium_crypto_xof_shake256_update(SodiumCryptoXofShake256State $state, string $message): void {}

function sodium_crypto_xof_shake256_squeeze(SodiumCryptoXofShake256State $state, int $length): string {}
```

The example follows `ext/sodium/tests/crypto_xof_shake256.phpt`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// One-shot: 32 bytes of output for the message "abc".
$output = sodium_crypto_xof_shake256(32, 'abc');
var_dump(bin2hex($output));

// Streaming: absorb the message in parts, then squeeze any amount of output.
$state = sodium_crypto_xof_shake256_init();
sodium_crypto_xof_shake256_update($state, 'a');
sodium_crypto_xof_shake256_update($state, 'bc');
var_dump(sodium_crypto_xof_shake256_squeeze($state, 32) === $output);

// A domain separation byte (0x01 to 0x7f) gives an independent output.
$separated = sodium_crypto_xof_shake256_init(0x42);
sodium_crypto_xof_shake256_update($separated, 'abc');
var_dump(sodium_crypto_xof_shake256_squeeze($separated, 32) !== $output);
```

Source: [UPGRADING L850-L853](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L850-L853)

### `sodium_crypto_xof_turboshake128()`, `sodium_crypto_xof_turboshake128_init()`, `sodium_crypto_xof_turboshake128_update()` and `sodium_crypto_xof_turboshake128_squeeze()`

The TurboSHAKE128 functions expose a further XOF of libsodium with the same API shape: a one-shot function and a streaming API of `_init()`, `_update()` and `_squeeze()` around a `SodiumCryptoXofTurboshake128State` object, with an optional domain separation byte.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_xof_turboshake128(int $length, string $message): string {}

function sodium_crypto_xof_turboshake128_init(?int $domain = null): SodiumCryptoXofTurboshake128State {}

function sodium_crypto_xof_turboshake128_update(SodiumCryptoXofTurboshake128State $state, string $message): void {}

function sodium_crypto_xof_turboshake128_squeeze(SodiumCryptoXofTurboshake128State $state, int $length): string {}
```

The example follows `ext/sodium/tests/crypto_xof_turboshake.phpt`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// One-shot: 32 bytes of output for the message "abc".
$output = sodium_crypto_xof_turboshake128(32, 'abc');
var_dump(bin2hex($output));

// Streaming: absorb the message in parts, then squeeze any amount of output.
$state = sodium_crypto_xof_turboshake128_init();
sodium_crypto_xof_turboshake128_update($state, 'a');
sodium_crypto_xof_turboshake128_update($state, 'bc');
var_dump(sodium_crypto_xof_turboshake128_squeeze($state, 32) === $output);

// A domain separation byte (0x01 to 0x7f) gives an independent output.
$separated = sodium_crypto_xof_turboshake128_init(0x42);
sodium_crypto_xof_turboshake128_update($separated, 'abc');
var_dump(sodium_crypto_xof_turboshake128_squeeze($separated, 32) !== $output);
```

Source: [UPGRADING L854-L857](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L854-L857)

### `sodium_crypto_xof_turboshake256()`, `sodium_crypto_xof_turboshake256_init()`, `sodium_crypto_xof_turboshake256_update()` and `sodium_crypto_xof_turboshake256_squeeze()`

The TurboSHAKE256 functions complete the XOF family with the same API shape around a `SodiumCryptoXofTurboshake256State` object.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_xof_turboshake256(int $length, string $message): string {}

function sodium_crypto_xof_turboshake256_init(?int $domain = null): SodiumCryptoXofTurboshake256State {}

function sodium_crypto_xof_turboshake256_update(SodiumCryptoXofTurboshake256State $state, string $message): void {}

function sodium_crypto_xof_turboshake256_squeeze(SodiumCryptoXofTurboshake256State $state, int $length): string {}
```

The example follows `ext/sodium/tests/crypto_xof_turboshake.phpt`.

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// One-shot: 32 bytes of output for the message "abc".
$output = sodium_crypto_xof_turboshake256(32, 'abc');
var_dump(bin2hex($output));

// Streaming: absorb the message in parts, then squeeze any amount of output.
$state = sodium_crypto_xof_turboshake256_init();
sodium_crypto_xof_turboshake256_update($state, 'a');
sodium_crypto_xof_turboshake256_update($state, 'bc');
var_dump(sodium_crypto_xof_turboshake256_squeeze($state, 32) === $output);

// A domain separation byte (0x01 to 0x7f) gives an independent output.
$separated = sodium_crypto_xof_turboshake256_init(0x42);
sodium_crypto_xof_turboshake256_update($separated, 'abc');
var_dump(sodium_crypto_xof_turboshake256_squeeze($separated, 32) !== $output);
```

Source: [UPGRADING L858-L861](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L858-L861)

### `sodium_crypto_kem_keypair()`, `sodium_crypto_kem_seed_keypair()`, `sodium_crypto_kem_secretkey()`, `sodium_crypto_kem_publickey()`, `sodium_crypto_kem_enc()` and `sodium_crypto_kem_dec()`

These functions expose the X-Wing KEM, a hybrid of ML-KEM768 and X25519 that `UPGRADING` calls libsodium's recommended KEM. `sodium_crypto_kem_keypair()` creates a key pair, and `sodium_crypto_kem_seed_keypair()` derives one deterministically from a seed of `SODIUM_CRYPTO_KEM_SEEDBYTES` bytes. `sodium_crypto_kem_secretkey()` and `sodium_crypto_kem_publickey()` extract the two keys. `sodium_crypto_kem_enc()` takes a public key and returns an array of the ciphertext and the shared secret; `sodium_crypto_kem_dec()` recovers the shared secret from the ciphertext with the secret key. They are available when PHP is built against libsodium 1.0.22 or later.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_kem_keypair(): string {}

function sodium_crypto_kem_seed_keypair(#[\SensitiveParameter] string $seed): string {}

function sodium_crypto_kem_secretkey(#[\SensitiveParameter] string $key_pair): string {}

function sodium_crypto_kem_publickey(#[\SensitiveParameter] string $key_pair): string {}

function sodium_crypto_kem_enc(string $public_key): array {}

function sodium_crypto_kem_dec(string $ciphertext, #[\SensitiveParameter] string $secret_key): string {}
```

The example follows `ext/sodium/tests/crypto_kem.phpt`. That test also shows implicit rejection: decapsulating a tampered ciphertext does not fail but returns a different shared secret of the same length.

> Not executed: needs libsodium 1.0.22 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// The recipient creates a key pair and publishes the public key.
$keypair = sodium_crypto_kem_keypair();
$publicKey = sodium_crypto_kem_publickey($keypair);
$secretKey = sodium_crypto_kem_secretkey($keypair);

// The sender encapsulates: a ciphertext to transmit and a shared secret to keep.
[$ciphertext, $sharedSecret] = sodium_crypto_kem_enc($publicKey);
var_dump(strlen($ciphertext) === SODIUM_CRYPTO_KEM_CIPHERTEXTBYTES);
var_dump(strlen($sharedSecret) === SODIUM_CRYPTO_KEM_SHAREDSECRETBYTES);

// The recipient decapsulates the same shared secret.
var_dump(sodium_crypto_kem_dec($ciphertext, $secretKey) === $sharedSecret);

// A key pair can be derived deterministically from a seed.
$seed = random_bytes(SODIUM_CRYPTO_KEM_SEEDBYTES);
var_dump(sodium_crypto_kem_seed_keypair($seed) === sodium_crypto_kem_seed_keypair($seed));
```

Source: [UPGRADING L862-L866](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L862-L866)

### `sodium_crypto_kem_mlkem768_keypair()`, `sodium_crypto_kem_mlkem768_seed_keypair()`, `sodium_crypto_kem_mlkem768_secretkey()`, `sodium_crypto_kem_mlkem768_publickey()`, `sodium_crypto_kem_mlkem768_enc()` and `sodium_crypto_kem_mlkem768_dec()`

These functions expose the ML-KEM768 (FIPS 203) KEM on its own, with the same six operations as the X-Wing functions and their own size constants (`SODIUM_CRYPTO_KEM_MLKEM768_*`). They are available when PHP is built against libsodium 1.0.22 or later.

Signatures (`ext/sodium/libsodium.stub.php`):

```php
function sodium_crypto_kem_mlkem768_keypair(): string {}

function sodium_crypto_kem_mlkem768_seed_keypair(#[\SensitiveParameter] string $seed): string {}

function sodium_crypto_kem_mlkem768_secretkey(#[\SensitiveParameter] string $key_pair): string {}

function sodium_crypto_kem_mlkem768_publickey(#[\SensitiveParameter] string $key_pair): string {}

function sodium_crypto_kem_mlkem768_enc(string $public_key): array {}

function sodium_crypto_kem_mlkem768_dec(string $ciphertext, #[\SensitiveParameter] string $secret_key): string {}
```

The example follows `ext/sodium/tests/crypto_kem_mlkem768.phpt`.

> Not executed: needs libsodium 1.0.22 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
// The recipient creates a key pair and publishes the public key.
$keypair = sodium_crypto_kem_mlkem768_keypair();
$publicKey = sodium_crypto_kem_mlkem768_publickey($keypair);
$secretKey = sodium_crypto_kem_mlkem768_secretkey($keypair);

// The sender encapsulates: a ciphertext to transmit and a shared secret to keep.
[$ciphertext, $sharedSecret] = sodium_crypto_kem_mlkem768_enc($publicKey);
var_dump(strlen($ciphertext) === SODIUM_CRYPTO_KEM_MLKEM768_CIPHERTEXTBYTES);
var_dump(strlen($sharedSecret) === SODIUM_CRYPTO_KEM_MLKEM768_SHAREDSECRETBYTES);

// The recipient decapsulates the same shared secret.
var_dump(sodium_crypto_kem_mlkem768_dec($ciphertext, $secretKey) === $sharedSecret);

// A key pair can be derived deterministically from a seed.
$seed = random_bytes(SODIUM_CRYPTO_KEM_MLKEM768_SEEDBYTES);
var_dump(sodium_crypto_kem_mlkem768_seed_keypair($seed) === sodium_crypto_kem_mlkem768_seed_keypair($seed));
```

Source: [UPGRADING L867-L873](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L867-L873)

## Standard

### `clamp()`

`clamp()` returns `$value` when it lies between `$min` and `$max`, and otherwise the nearer bound. The bounds are inclusive. The RFC defines the result, the accepted values and the way they are compared as equivalent to `max($min, min($max, $value))`, so integers, floats, strings and comparable objects work. A `ValueError` is thrown when `$min` is greater than `$max` or when a bound is `NAN`.

Signature (`ext/standard/basic_functions.stub.php`):

```php
function clamp(mixed $value, mixed $min, mixed $max): mixed {}
```

```php
<?php
var_dump(clamp(5, 1, 10));       // inside the range: the value is returned
var_dump(clamp(-3, 1, 10));      // below the range: the lower bound
var_dump(clamp(42, 1, 10));      // above the range: the upper bound
var_dump(clamp(2.5, 1, 3));
var_dump(clamp(0, 1.3, 3.4));
var_dump(clamp('d', 'c', 'g'));
var_dump(clamp(min: 0, value: 135, max: 90));
var_dump(clamp(NAN, 4, 6));      // NAN as the value is returned as is

echo clamp(
    new DateTimeImmutable('2025-08-01'),
    new DateTimeImmutable('2025-08-15'),
    new DateTimeImmutable('2025-09-15'),
)->format('Y-m-d'), "\n";

foreach ([[4, 8, 6], [4, NAN, 6], [4, 6, NAN]] as [$value, $min, $max]) {
    try {
        clamp($value, $min, $max);
    } catch (ValueError $e) {
        echo $e::class, ': ', $e->getMessage(), "\n";
    }
}
```

```text
int(5)
int(1)
int(10)
float(2.5)
float(1.3)
string(1) "d"
int(90)
float(NAN)
2025-08-15
ValueError: clamp(): Argument #2 ($min) must be smaller than or equal to argument #3 ($max)
ValueError: clamp(): Argument #2 ($min) must not be NAN
ValueError: clamp(): Argument #3 ($max) must not be NAN
```

Source: [UPGRADING L876-L878](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L876-L878), RFC: <https://wiki.php.net/rfc/clamp_v2>

### `stream_last_errors()` and `stream_clear_errors()`

`stream_last_errors()` returns the errors of the most recently stored stream operation as a list of `StreamError` objects, with the primary error first. Which errors are stored depends on the `error_store` and `error_mode` options of the stream context; in the default mode nothing is stored. `stream_clear_errors()` empties the store. The RFC notes that clearing is not needed to separate one operation from the next, because `stream_last_errors()` only ever returns the errors of the most recent stored operation.

Signatures (`ext/standard/basic_functions.stub.php`):

```php
/**
 * @return array<int, StreamError>
 */
function stream_last_errors(): array {}

function stream_clear_errors(): void {}
```

```php
<?php
$context = stream_context_create([
    'stream' => [
        'error_mode' => StreamErrorMode::Silent,
        'error_store' => StreamErrorStore::All,
    ],
]);

// No warning is emitted; the error is stored instead.
$stream = fopen('/nonexistent/file.txt', 'r', false, $context);
var_dump($stream);

$errors = stream_last_errors();
var_dump(count($errors));
foreach ($errors as $error) {
    echo $error->code->name, ' | ', $error->wrapperName, ' | ', $error->message, "\n";
    var_dump($error->terminating, $error->severity === E_WARNING);
}

stream_clear_errors();
var_dump(stream_last_errors());
```

```text
bool(false)
int(1)
OpenFailed | plainfile | Failed to open stream: No such file or directory
bool(true)
bool(true)
array(0) {
}
```

Source: [UPGRADING L879-L880](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L879-L880), RFC: <https://wiki.php.net/rfc/stream_errors>

### `stream_socket_get_crypto_status()`

`stream_socket_get_crypto_status()` returns the crypto status of a stream as one of the new constants `STREAM_CRYPTO_STATUS_NONE`, `STREAM_CRYPTO_STATUS_WANT_READ` and `STREAM_CRYPTO_STATUS_WANT_WRITE`. The `NEWS` file describes the addition as exposing the OpenSSL `WANT_READ` and `WANT_WRITE` states. In the example a non-blocking TLS handshake that is still waiting for the peer reports `STREAM_CRYPTO_STATUS_WANT_READ`.

Signature (`ext/standard/basic_functions.stub.php`):

```php
/**
 * @param resource $stream
 */
function stream_socket_get_crypto_status($stream): int {}
```

```php
<?php
var_dump(STREAM_CRYPTO_STATUS_NONE, STREAM_CRYPTO_STATUS_WANT_READ, STREAM_CRYPTO_STATUS_WANT_WRITE);

$server = stream_socket_server('tcp://127.0.0.1:0');
$client = stream_socket_client('tcp://' . stream_socket_get_name($server, false));
$peer = stream_socket_accept($server);

// No TLS operation is pending on a plain socket.
var_dump(stream_socket_get_crypto_status($client) === STREAM_CRYPTO_STATUS_NONE);

// Start a non-blocking TLS handshake. The peer never answers, so the handshake
// stays pending (0) while the client waits to read the reply.
stream_set_blocking($client, false);
var_dump(stream_socket_enable_crypto($client, true, STREAM_CRYPTO_METHOD_TLS_CLIENT));
var_dump(stream_socket_get_crypto_status($client) === STREAM_CRYPTO_STATUS_WANT_READ);
```

```text
int(0)
int(1)
int(2)
bool(true)
int(0)
bool(true)
```

Source: [UPGRADING L881-L881](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L881-L881)

## URI

### `Uri\Rfc3986\Uri::getUriType()` and `Uri\WhatWg\Url::isSpecialScheme()`

`getUriType()` returns the kind of RFC 3986 URI reference as a case of the enum `Uri\Rfc3986\UriType`: `Uri`, `AbsolutePathReference`, `RelativePathReference` or `NetworkPathReference`. `isSpecialScheme()` tells whether a WHATWG URL uses one of the special schemes (`http`, `https`, `ftp`, `file`, `ws`, `wss`). The RFC declares `getUriType()` with the return type `UriType`; the stub at the tag declares it nullable.

Signatures (`ext/uri/php_uri.stub.php`):

```php
// Uri\Rfc3986\Uri
public function getUriType(): ?\Uri\Rfc3986\UriType {}

// Uri\WhatWg\Url
public function isSpecialScheme(): bool {}
```

```php
<?php
use Uri\Rfc3986\Uri;
use Uri\WhatWg\Url;

foreach (['https://example.com', 'https:', '/foo', 'foo', '//host.com/foo'] as $input) {
    printf("%-20s %s\n", $input, new Uri($input)->getUriType()->name);
}

var_dump(new Url('https://example.com')->isSpecialScheme());
var_dump(new Url('custom:example')->isSpecialScheme());
```

```text
https://example.com  Uri
https:               Uri
/foo                 AbsolutePathReference
foo                  RelativePathReference
//host.com/foo       NetworkPathReference
bool(true)
bool(false)
```

Source: [UPGRADING L884-L885](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L884-L885), RFC: <https://wiki.php.net/rfc/uri_followup#uri_type_detection>

### `Uri\Rfc3986\Uri::getHostType()` and `Uri\WhatWg\Url::getHostType()`

Both methods return the kind of the host component, or `null` when there is no host. The RFC 3986 class returns a case of `Uri\Rfc3986\UriHostType` (`IpV4`, `IpV6`, `IpVFuture`, `RegisteredName`); the WHATWG class returns a case of `Uri\WhatWg\UrlHostType` (`IpV4`, `IpV6`, `Domain`, `Opaque`, `Empty`).

Signatures (`ext/uri/php_uri.stub.php`):

```php
// Uri\Rfc3986\Uri
public function getHostType(): ?\Uri\Rfc3986\UriHostType {}

// Uri\WhatWg\Url
public function getHostType(): ?\Uri\WhatWg\UrlHostType {}
```

```php
<?php
use Uri\Rfc3986\Uri;
use Uri\WhatWg\Url;

echo "Uri\\Rfc3986\\Uri::getHostType()\n";
foreach ([
    'https://192.168.0.1/',
    'https://[2001:db8::1]/',
    'https://[v1.1.2.3]/',
    'https://example.com/',
    'mailto:john.doe@example.com',
    '/foo/bar',
] as $input) {
    printf("  %-28s %s\n", $input, new Uri($input)->getHostType()?->name ?? 'null');
}

echo "Uri\\WhatWg\\Url::getHostType()\n";
foreach ([
    'https://192.168.0.1/',
    'https://[2001:db8::1]/',
    'https://example.com/',
    'file:///C:/a.txt',
    'git://example.com/whatwg/url.git',
    'mailto:john.doe@example.com',
] as $input) {
    printf("  %-34s %s\n", $input, new Url($input)->getHostType()?->name ?? 'null');
}
```

```text
Uri\Rfc3986\Uri::getHostType()
  https://192.168.0.1/         IpV4
  https://[2001:db8::1]/       IpV6
  https://[v1.1.2.3]/          IpVFuture
  https://example.com/         RegisteredName
  mailto:john.doe@example.com  null
  /foo/bar                     null
Uri\WhatWg\Url::getHostType()
  https://192.168.0.1/               IpV4
  https://[2001:db8::1]/             IpV6
  https://example.com/               Domain
  file:///C:/a.txt                   Empty
  git://example.com/whatwg/url.git   Opaque
  mailto:john.doe@example.com        null
```

Source: [UPGRADING L886-L887](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L886-L887), RFC: <https://wiki.php.net/rfc/uri_followup#host_type_detection>

## Zip

### `ZipArchive::openString()`

`ZipArchive::openString()` opens a zip archive that is held in a string instead of a file. `$flags` takes `ZipArchive` open flags such as `ZipArchive::RDONLY`. Called without arguments it starts a new, empty in-memory archive. It returns `true` on success and a `ZipArchive::ER_*` error code otherwise.

Signature (`ext/zip/php_zip.stub.php`):

```php
public function openString(string $data = '', int $flags = 0): bool|int {}
```

Requires the `zip` extension.

```php
<?php
// An archive held in a string (built here with closeString()).
$builder = new ZipArchive();
$builder->openString();
$builder->addFromString('hello.txt', 'Hello from memory');
$builder->addFromString('data/values.json', '[1,2,3]');
$bytes = $builder->closeString();

$zip = new ZipArchive();
var_dump($zip->openString($bytes, ZipArchive::RDONLY));
var_dump($zip->numFiles);
var_dump($zip->getFromName('hello.txt'));
var_dump($zip->addFromString('more.txt', 'x'));   // opened read-only: rejected
$zip->close();

// A string that is not a zip archive yields a ZipArchive::ER_* code instead of true.
var_dump(new ZipArchive()->openString('not a zip archive') === ZipArchive::ER_NOZIP);

// Without arguments an empty in-memory archive is started.
var_dump(new ZipArchive()->openString());
```

```text
bool(true)
int(2)
string(17) "Hello from memory"
bool(false)
bool(true)
bool(true)
```

Source: [UPGRADING L890-L890](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L890-L890)

### `ZipArchive::closeString()`

`ZipArchive::closeString()` closes an archive opened with `openString()` and returns its contents as a string, including changes made since it was opened. Calling it on an archive that is not open throws `ValueError`. Calling it on an archive opened with `open()` throws `Error` with the message `ZipArchive::closeString can only be called on an archive opened with ZipArchive::openString` ([ext/zip/php_zip.c L1771-L1775](https://github.com/php/php-src/blob/php-8.6.0/ext/zip/php_zip.c#L1771-L1775)).

Signature (`ext/zip/php_zip.stub.php`):

```php
public function closeString(): string|false {}
```

Requires the `zip` extension.

```php
<?php
// Build an archive entirely in memory and get its bytes.
$zip = new ZipArchive();
$zip->openString();
$zip->addFromString('hello.txt', 'Hello from memory');
$bytes = $zip->closeString();
var_dump(substr($bytes, 0, 2), strlen($bytes) > 0);

// Modify an in-memory archive and get the new bytes back.
$zip = new ZipArchive();
$zip->openString($bytes);
$zip->addFromString('added.txt', 'new entry');
$zip->deleteName('hello.txt');
$modified = $zip->closeString();

$check = new ZipArchive();
$check->openString($modified, ZipArchive::RDONLY);
var_dump($check->numFiles, $check->getNameIndex(0));
$check->close();

// closeString() needs an open archive.
try {
    new ZipArchive()->closeString();
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(2) "PK"
bool(true)
int(1)
string(9) "added.txt"
ValueError: Invalid or uninitialized Zip object
```

Source: [UPGRADING L891-L891](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L891-L891)
