# New features in PHP 8.6.0

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This file covers section 2, "New Features", of the `UPGRADING` file at the tag, component by component in the order `UPGRADING` uses. Signatures of the new functions and methods are in `new-functions.md`; the new classes, interfaces and enums are in `new-classes.md`.

Every example was executed on PHP 8.6.0 and is followed by the output of that run. Scripts were passed to `php` on standard input, so messages name the file `Standard input code`. An example that could not be executed is marked `Not executed` and has no output block. Examples that need a server start one themselves as a child process on the loopback interface.

## Core: language and syntax

### Partial function application with `?` and `...` placeholders

A call in which at least one argument is replaced by `?` or `...` does not call the function. It returns a `Closure` that stores the function together with the arguments that were given. `?` stands for exactly one argument at that position; `...` stands for zero or more remaining arguments. The parameters of the closure take their name, type and by-reference flag from the underlying function, so the closure can be inspected with Reflection; whether a default value is kept depends on the placeholder, as shown below. The RFC applies this to every callable: functions, static and instance methods, closures and invokable objects.

```php
<?php
function volume(int $length, int $width, int $height = 1): int
{
    return $length * $width * $height;
}

// "?" reserves exactly one argument; the other arguments are bound now.
$withLength2 = volume(2, ?, 5);
var_dump($withLength2(3));

// "..." means "all remaining parameters", keeping their defaults.
$fromWidth = volume(2, ...);
var_dump($fromWidth(3), $fromWidth(3, 4));

// Named placeholders appear in the closure in the order they are written.
$reordered = volume(height: ?, length: ?, width: 1);
var_dump($reordered(10, 2));

// Binding every argument and adding "..." delays the call.
$later = volume(2, 3, 4, ...);
var_dump($later());

// The result is a Closure whose signature is derived from the function.
echo new ReflectionFunction($withLength2);

// Typical use: a unary callback.
var_dump(array_map(str_replace('hello', 'hi', ?), ['hello world', 'oh hello']));
```

```text
int(30)
int(6)
int(24)
int(20)
int(24)
Closure [ <user> static function {closure:pfa:Standard input code:8} ] {
  @@ Standard input code 8 - 8

  - Bound Variables [2] {
      Variable #0 [ $length ]
      Variable #1 [ $height ]
  }

  - Parameters [1] {
    Parameter #0 [ <required> int $width ]
  }
  - Return [ int ]
}
array(2) {
  [0]=>
  string(8) "hi world"
  [1]=>
  string(5) "oh hi"
}
```

Positional placeholders and `...` keep the parameter order of the original function. Named placeholders (`name: ?`) are placed into the closure in the order in which they are written, which reorders parameters. `...` after all parameters are bound is legal and gives a closure without required parameters, that is, a delayed call.

#### `?` placeholders are always required parameters

A parameter produced by a `?` placeholder is a required parameter of the closure, even when the original parameter has a default value. Parameters pulled in by `...` keep their default values. This rule comes from the follow-up RFC "Partial Function Application: Handling of Optional Parameters"; the first RFC text, which let `?` inherit optionality, does not describe PHP 8.6.0.

```php
<?php
function example(mixed $a, string $b = 'default', string $c = 'also optional'): string
{
    return "$a/$b/$c";
}

$viaQuestionMark = example(?, ?);
$viaEllipsis = example('foo', ...);

foreach (['example(?, ?)' => $viaQuestionMark, "example('foo', ...)" => $viaEllipsis] as $label => $closure) {
    $r = new ReflectionFunction($closure);
    echo $label, ': ', $r->getNumberOfRequiredParameters(), ' required of ', $r->getNumberOfParameters(), "\n";
}

var_dump($viaQuestionMark('x', 'y'));
var_dump($viaEllipsis());

try {
    $viaQuestionMark('x');
} catch (ArgumentCountError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
example(?, ?): 2 required of 2
example('foo', ...): 0 required of 2
string(17) "x/y/also optional"
string(25) "foo/default/also optional"
ArgumentCountError: Too few arguments to function {closure:pfa:Standard input code:7}(), 1 passed in Standard input code on line 19 and exactly 2 expected
```

#### Methods, evaluation order and extra arguments

A partial application of a static method or a function gives a static closure; a partial application of an instance method stays bound to the object. The arguments of a partial application are evaluated when the closure is created, not when it is called. Extra arguments passed to the closure are dropped unless the partial application ends with `...`.

```php
<?php
class Point
{
    public function __construct(public int $x = 0, public int $y = 0) {}

    public static function make(int $x, int $y): self
    {
        return new self($x, $y);
    }

    public function shift(int $dx, int $dy): self
    {
        return new self($this->x + $dx, $this->y + $dy);
    }
}

// Static method: the resulting closure is static.
$onXAxis = Point::make(?, 0);
$p = $onXAxis(5);

// Instance method: the closure stays bound to $p, and can be refined again.
$shift = $p->shift(?, ?);
$shiftUp = $shift(0, ?);
var_dump($shiftUp(7));

// Arguments of a partial application are evaluated when the closure is created.
function label(): string
{
    echo "label() evaluated\n";
    return 'total';
}
$printer = printf("%s: %d\n", label(), ?);
echo "before call\n";
$printer(42);

// Pipe operator with a partial application on the right-hand side.
$result = ' php 8.6 ' |> trim(?) |> str_replace(' ', '-', ?) |> strtoupper(...);
var_dump($result);

// Extra arguments are dropped without "...", and passed on with it.
function count_args(int $i, int $j): int
{
    return func_num_args();
}
var_dump(count_args(1, ?)(2, 'extra'), count_args(1, ?, ...)(2, 'extra'));
```

```text
object(Point)#5 (2) {
  ["x"]=>
  int(5)
  ["y"]=>
  int(7)
}
label() evaluated
before call
total: 42
string(7) "PHP-8.6"
int(2)
int(3)
```

#### Errors

The number of placeholders must fit the function: too few or too many arguments throw `ArgumentCountError` when the closure is created, and a named argument that targets a parameter already covered by a placeholder throws `Error`.

```php
<?php
function stuff(int $i, string $s, float $f, int $m = 0): string
{
    return "$i $s $f $m";
}

try {
    $c = stuff(?);
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

try {
    $c = stuff(?, ?, ?, ?, ?);
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

try {
    $c = stuff(?, ?, 3.5, i: 5);
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
ArgumentCountError: Partial application of stuff() expects at least 3 arguments, 1 given
ArgumentCountError: Partial application of stuff() expects at most 4 arguments, 5 given
Error: Named parameter $i overwrites previous placeholder
```

`new` expressions cannot be partially applied; static factory methods can.

```php
<?php
class E
{
    public function __construct(private int $x, private int $y) {}
}

$e = new E(1, ?);
```

```text
Fatal error: Cannot create Closure for new expression in Standard input code on line 7
Stack trace:
#0 {main}
```

The RFC also excludes the functions that cannot be called dynamically, the same list as for first-class callable syntax; it names `compact()`, `extract()`, `func_get_arg()` and `get_defined_vars()`.

#### Partial application in constant expressions

A partial application may be used in a constant expression when all of its arguments are constant expressions.

```php
<?php
function scale(int $factor, int $value): int
{
    return $factor * $value;
}

class Shape
{
    public const FACTOR = 3;

    public function __construct(
        private Closure $resize = scale(self::FACTOR, ?),
    ) {}

    public function resize(int $value): int
    {
        return ($this->resize)($value);
    }
}

var_dump(new Shape()->resize(7));
```

```text
int(21)
```

Source: [UPGRADING L368-L369](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L368-L369), RFC: <https://wiki.php.net/rfc/partial_function_application_v2>, follow-up RFC: <https://wiki.php.net/rfc/partial_function_application_optional_placeholder>

### Readonly properties with default values

Instance `readonly` properties may declare a default value. The same holds for the properties of a `readonly class`, which are implicitly readonly. No syntax is added: the compile-time error that rejected such a default is removed, and the default follows the rules of non-readonly property defaults. The default counts as the initialising assignment, so the property cannot be assigned afterwards. The RFC motivates the change with get-only interface properties (`{ get; }`), which a readonly property with a default satisfies without a constructor.

```php
<?php
interface Rule
{
    public string $parser { get; }
}

final class JsonRule implements Rule
{
    public readonly string $parser = 'json';
}

final readonly class XmlRule implements Rule
{
    public string $parser = 'xml';

    public function rename(string $parser): void
    {
        $this->parser = $parser;
    }
}

var_dump(new JsonRule()->parser);
var_dump(new XmlRule()->parser);

try {
    new XmlRule()->rename('yaml');
} catch (Error $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

$property = new ReflectionProperty(JsonRule::class, 'parser');
var_dump($property->isReadOnly(), $property->hasDefaultValue(), $property->getDefaultValue());
```

```text
string(4) "json"
string(3) "xml"
Error: Cannot modify readonly property XmlRule::$parser
bool(true)
bool(true)
string(4) "json"
```

Source: [UPGRADING L360-L361](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L360-L361), RFC: <https://wiki.php.net/rfc/readonly_property_defaults>

### `#[\Override]` on class constants and enum cases

`#[\Override]` can be placed on a class constant. The class must then inherit a constant of the same name from a parent class or an implemented interface; public and protected constants satisfy the attribute, private ones do not. Enum cases are class constants internally, so a case marked `#[\Override]` must override a constant of an implemented interface. The attribute also works on constants of interfaces, anonymous classes and enums, and a trait constant carrying it is checked in the class that uses the trait.

```php
<?php
interface HasVersion
{
    public const VERSION = 1;
}

class Base
{
    protected const LIMIT = 10;
}

class Child extends Base implements HasVersion
{
    #[\Override]
    public const LIMIT = 20;
}

enum Status implements HasVersion
{
    #[\Override]
    case VERSION;
}

var_dump(Child::LIMIT, Status::VERSION);
```

```text
int(20)
enum(Status::VERSION)
```

Without a matching inherited constant the class does not compile:

```php
<?php
class Demo
{
    #[\Override]
    public const C = 'C';
}
```

```text
Fatal error: Demo::C has #[\Override] attribute, but no matching parent constant exists in Standard input code on line 2
Stack trace:
#0 {main}
```

Source: [UPGRADING L366-L367](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L366-L367), RFC: <https://wiki.php.net/rfc/override_constants>

### `__debugInfo()` on enums

Enums may define the `__debugInfo()` magic method. Before 8.6 enums rejected every magic method except `__call()`, `__callStatic()` and `__invoke()`. The usual validation of `__debugInfo()` (visibility, arguments, return type) applies. `var_dump()` then prints the returned array for the case.

```php
<?php
enum Suit: string
{
    case Hearts = 'H';
    case Spades = 'S';

    public function __debugInfo(): array
    {
        return [self::class . '::' . $this->name . ' = ' . $this->value];
    }
}

var_dump(Suit::Hearts);
```

```text
enum(Suit::Hearts) (1) {
  [0]=>
  string(16) "Suit::Hearts = H"
}
```

Source: [UPGRADING L364-L365](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L364-L365), RFC: <https://wiki.php.net/rfc/debugable-enums>

### Property writes on objects stored in constants

Properties of an object that is reached through a constant can be written directly: `CONST_OBJ->prop = $value`. This covers global constants and class constants, and besides plain assignment also compound assignment, increment and decrement, `isset()`, `unset()` and passing the property by reference. Before 8.6 such a write failed with "Cannot use temporary expression in write context". The constant itself still cannot be rebound, and array (dimension) writes are unchanged.

```php
<?php
const CONFIG = new stdClass();

class Registry
{
    const SHARED = CONFIG;
}

CONFIG->debug = true;
CONFIG->hits = 0;
CONFIG->hits++;
CONFIG->hits += 10;
Registry::SHARED->name = 'app';

var_dump(CONFIG);

unset(CONFIG->debug);
var_dump(isset(CONFIG->debug));

function reset_counter(int &$counter): void
{
    $counter = 0;
}
reset_counter(CONFIG->hits);
var_dump(CONFIG->hits);
```

```text
object(stdClass)#1 (3) {
  ["debug"]=>
  bool(true)
  ["hits"]=>
  int(11)
  ["name"]=>
  string(3) "app"
}
bool(false)
int(0)
```

Source: [UPGRADING L370-L372](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L370-L372), RFC: <https://wiki.php.net/rfc/const_object_property_write>

### Reference assignment on a `WeakMap` key that is not present

A reference can be taken to a `WeakMap` entry whose key is not in the map yet. The entry is created, and writing through the reference changes the value stored in the map.

```php
<?php
$map = new WeakMap();
$key = new stdClass();

$value = &$map[$key];
var_dump(isset($map[$key]), count($map));

$value = 'assigned through the reference';
var_dump($map[$key]);
```

```text
bool(true)
int(1)
string(30) "assigned through the reference"
```

Source: [UPGRADING L362-L363](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L362-L363)

## Curl

### `CURLOPT_SEEKFUNCTION` and the `CURL_SEEKFUNC_*` constants

`CURLOPT_SEEKFUNCTION` registers a callback that repositions a streamed request body. libcurl calls it when it has to rewind and resend the body: on a redirect, during multi-pass authentication or when a reused connection is retried. Without the callback such a transfer fails with `CURLE_SEND_FAIL_REWIND`. The callback receives the `CurlHandle`, the offset and the origin, and must return `CURL_SEEKFUNC_OK`, `CURL_SEEKFUNC_FAIL` or `CURL_SEEKFUNC_CANTSEEK`.

In the example the first response is a 307 redirect, so libcurl asks the callback to seek to offset 0 before it sends the body a second time.

```php
<?php
// A two-request HTTP server on the loopback interface, started as a child process.
// It answers the first upload with a 307 redirect and echoes the second one.
$serverCode = <<<'PHP'
$server = stream_socket_server('tcp://127.0.0.1:0');
echo stream_socket_get_name($server, false), "\n";
for ($i = 0; $i < 2; $i++) {
    $connection = stream_socket_accept($server, 10);
    $request = '';
    while (!str_contains($request, "\r\n\r\n")) {
        $request .= fread($connection, 8192);
    }
    [$head, $body] = explode("\r\n\r\n", $request, 2);
    preg_match('/Content-Length: (\d+)/i', $head, $match);
    while (strlen($body) < (int) $match[1]) {
        $body .= fread($connection, 8192);
    }
    if ($i === 0) {
        fwrite($connection, "HTTP/1.1 307 Temporary Redirect\r\nLocation: /final\r\nContent-Length: 0\r\nConnection: close\r\n\r\n");
    } else {
        $reply = "received: $body";
        fwrite($connection, "HTTP/1.1 200 OK\r\nContent-Length: " . strlen($reply) . "\r\nConnection: close\r\n\r\n$reply");
    }
    fclose($connection);
}
PHP;

$process = proc_open([PHP_BINARY, '-r', $serverCode], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

$body = 'Hello cURL seek!';
$offset = 0;
$seekCalls = [];

$ch = curl_init("http://$address/upload");
curl_setopt($ch, CURLOPT_UPLOAD, true);
curl_setopt($ch, CURLOPT_INFILESIZE, strlen($body));
curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_READFUNCTION, function (CurlHandle $ch, $stream, int $length) use ($body, &$offset): string {
    $chunk = substr($body, $offset, $length);
    $offset += strlen($chunk);
    return $chunk;
});
curl_setopt($ch, CURLOPT_SEEKFUNCTION, function (CurlHandle $ch, int $position, int $origin) use (&$offset, &$seekCalls): int {
    $seekCalls[] = [$position, $origin === SEEK_SET];
    if ($origin !== SEEK_SET) {
        return CURL_SEEKFUNC_CANTSEEK;
    }
    $offset = $position;
    return CURL_SEEKFUNC_OK;
});

var_dump(curl_exec($ch));
var_dump($seekCalls);
var_dump(CURL_SEEKFUNC_OK, CURL_SEEKFUNC_FAIL, CURL_SEEKFUNC_CANTSEEK);

proc_close($process);
```

```text
string(26) "received: Hello cURL seek!"
array(1) {
  [0]=>
  array(2) {
    [0]=>
    int(0)
    [1]=>
    bool(true)
  }
}
int(0)
int(1)
int(2)
```

Source: [UPGRADING L380-L385](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L380-L385)

### `size_delivered` in `curl_getinfo()` and `CURLINFO_SIZE_DELIVERED`

The array returned by `curl_getinfo()` has a new key `size_delivered`: the total number of bytes passed to the download write callback. The same value is returned by `curl_getinfo($ch, CURLINFO_SIZE_DELIVERED)`. Both need libcurl 8.20.0 or later; the stub declares the constant only under `LIBCURL_VERSION_NUM >= 0x081400`. The php-src test `ext/curl/tests/curl_getinfo_CURLINFO_SIZE_DELIVERED.phpt` expects `0` before the transfer and a positive integer, identical in both forms, after it.

> Not executed: needs libcurl 8.20.0 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$ch = curl_init('http://127.0.0.1:8080/');
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

// Before the transfer the value is 0.
var_dump(curl_getinfo($ch)['size_delivered']);

curl_exec($ch);

// After the transfer: bytes passed to the write callback.
var_dump(curl_getinfo($ch)['size_delivered']);
var_dump(curl_getinfo($ch, CURLINFO_SIZE_DELIVERED));
```

Source: [UPGRADING L375-L379](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L375-L379)

## Date

### `Time\Duration` class

`Time\Duration` represents a span of elapsed time ("stop-watch" time) with nanosecond precision, independent of time zones and calendars. It is a final readonly class with the properties `$seconds`, `$nanoseconds` and `$negative`, created through named constructors such as `fromSeconds()` and `fromMilliseconds()`. Arithmetic methods return new objects, and durations can be compared with the comparison operators. `Time\TimeException` is thrown for unparsable input and for results outside the representable range.

The RFC changes no existing function to accept a `Time\Duration`. At the tag the only stub that takes one is `Io\Poll\Context::wait()`. The full API is in `new-classes.md`.

```php
<?php
use Time\Duration;

$oneSecond = Duration::fromSeconds(1);
$halfSecond = $oneSecond->divideBy(2);
$onePointFive = $oneSecond->add($halfSecond);
var_dump($onePointFive->seconds, $onePointFive->nanoseconds, $onePointFive->negative);

// Exponential back-off: 100 ms doubled five times.
$delay = Duration::fromMilliseconds(100)->multiplyBy(2 ** 5);
printf("%d.%09d s\n", $delay->seconds, $delay->nanoseconds);

// Durations compare with the usual operators.
var_dump($halfSecond < $oneSecond, Duration::fromMinutes(1) == Duration::fromSeconds(60));

// Io\Poll\Context::wait() takes its timeout as a Duration.
var_dump(new Io\Poll\Context()->wait(Duration::fromMilliseconds(10)));

// Existing functions such as sleep() keep their int parameters.
try {
    sleep($oneSecond);
} catch (TypeError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
int(1)
int(500000000)
bool(false)
3.200000000 s
bool(true)
bool(true)
array(0) {
}
sleep(): Argument #1 ($seconds) must be of type int, Time\Duration given
```

Source: [UPGRADING L388-L389](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L388-L389), RFC: <https://wiki.php.net/rfc/duration_class>

## Fileinfo

### `finfo_file()` on remote streams

`finfo_file()` works with remote streams, for example an `http://` URL. The `NEWS` file lists the change as the fix for GH-20679 ("finfo_file() doesn't work on remote resources").

```php
<?php
// A one-request HTTP server on the loopback interface, started as a child process.
$serverCode = <<<'PHP'
$server = stream_socket_server('tcp://127.0.0.1:0');
echo stream_socket_get_name($server, false), "\n";
$connection = stream_socket_accept($server, 10);
fread($connection, 8192);
fwrite($connection, "HTTP/1.0 200 OK\r\n\r\n<html>foo");
fclose($connection);
PHP;

$process = proc_open([PHP_BINARY, '-r', $serverCode], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

$finfo = finfo_open();
var_dump(finfo_file($finfo, "http://$address/page"));

proc_close($process);
```

```text
string(51) "HTML document, ASCII text, with no line terminators"
```

Source: [UPGRADING L392-L392](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L392-L392)

## GMP

### `gmp_powm_sec()`

`gmp_powm_sec()` is modular exponentiation that is "side-channel quiet". In the run below it returns the same result as `gmp_powm()`, but the exponent must be greater than 0 and the modulus must be odd. It needs GNU MP 5.0.0 or later and is not available on the official Windows builds, which use MPIR.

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

Source: [UPGRADING L395-L397](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L395-L397)

### `gmp_prevprime()`

`gmp_prevprime()` returns the largest prime smaller than the given number. The optional by-reference parameter `$definitely_prime` is set to `true` when the result is definitely prime and to `false` when it is only probably prime. A `ValueError` is thrown when no such prime exists. The function exists only when PHP is built against GNU MP 6.3.0 or later; it is not available on the official Windows builds, which use MPIR.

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

Source: [UPGRADING L398-L403](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L398-L403)

## Intl

### `IntlDatePatternGenerator::getSkeleton()` and `getBaseSkeleton()`

Two static methods turn a date/time pattern into its skeleton. `getSkeleton()` returns the unique skeleton: the pattern fields without literals, in canonical order and with their field widths. `getBaseSkeleton()` returns the base skeleton, which normalizes some widths, such as numeric month and day widths, but retains textual distinctions such as `MMM` versus `MMMMM`; the contrasting cases are shown in `new-functions.md`. Both return `false` on failure.

Requires the `intl` extension.

```php
<?php
foreach (['dd/MMM', "'at' HH:mm", 'yyyy-MM-dd', 'HH:mm:ss zzz dd/MM/y'] as $pattern) {
    printf(
        "%-22s skeleton=%-16s base=%s\n",
        $pattern,
        IntlDatePatternGenerator::getSkeleton($pattern),
        IntlDatePatternGenerator::getBaseSkeleton($pattern),
    );
}

// A skeleton can be fed back to a generator to get the pattern for another locale.
$skeleton = IntlDatePatternGenerator::getSkeleton('yyyy-MM-dd');
var_dump(IntlDatePatternGenerator::create('de_DE')->getBestPattern($skeleton));
```

```text
dd/MMM                 skeleton=MMMdd            base=MMMd
'at' HH:mm             skeleton=HHmm             base=Hm
yyyy-MM-dd             skeleton=yyyyMMdd         base=yMd
HH:mm:ss zzz dd/MM/y   skeleton=yMMddHHmmsszzz   base=yMdHmsz
string(10) "dd.MM.yyyy"
```

Source: [UPGRADING L406-L408](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L406-L408)

### `Locale::getDisplayKeyword()` and `Locale::getDisplayKeywordValue()`

`Locale::getDisplayKeyword()` returns the localised name of a locale keyword such as `calendar` or `collation`. `Locale::getDisplayKeywordValue()` returns the localised name of the value that a locale assigns to a keyword. They expose ICU's `uloc_getDisplayKeyword()` and `uloc_getDisplayKeywordValue()` and complete the existing `Locale::getDisplay*()` family. The procedural aliases are `locale_get_display_keyword()` and `locale_get_display_keyword_value()`.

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

Source: [UPGRADING L409-L412](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L409-L412), RFC: <https://wiki.php.net/rfc/getdisplaykeyword_and_getdisplaykeywordvalue>

### `IntlNumberRangeFormatter`

`IntlNumberRangeFormatter` formats an interval of two numbers. It is created from a number skeleton, a locale, a collapse mode (`COLLAPSE_AUTO`, `COLLAPSE_NONE`, `COLLAPSE_UNIT`, `COLLAPSE_ALL`) and an identity fallback (`IDENTITY_FALLBACK_SINGLE_VALUE`, `IDENTITY_FALLBACK_APPROXIMATELY_OR_SINGLE_VALUE`, `IDENTITY_FALLBACK_APPROXIMATELY`, `IDENTITY_FALLBACK_RANGE`). The collapse mode decides whether repeated parts such as the unit are written once or twice; the identity fallback decides what is printed when both ends format to the same text. The class is supported as of ICU 63. Signature and more examples are in `new-classes.md`.

Requires the `intl` extension.

```php
<?php
$formatter = IntlNumberRangeFormatter::createFromSkeleton(
    'measure-unit/length-meter',
    'en_US',
    IntlNumberRangeFormatter::COLLAPSE_AUTO,
    IntlNumberRangeFormatter::IDENTITY_FALLBACK_APPROXIMATELY,
);

echo $formatter->format(1.1, 2.2), "\n";
echo $formatter->format(100, 200), "\n";
echo $formatter->format(5, 5), "\n";     // both ends equal: the identity fallback applies
```

```text
1.1–2.2 m
100–200 m
~5 m
```

Source: [UPGRADING L413-L422](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L413-L422)

### `Spoofchecker::areBidiConfusable()` with `Spoofchecker::LTR` and `Spoofchecker::RTL`

`areBidiConfusable()` checks whether two strings are confusable when displayed in a given text direction. The direction is one of the new constants `Spoofchecker::LTR` and `Spoofchecker::RTL`; any other value throws `ValueError`. An optional by-reference argument receives the kind of confusability that was found. The method and the constants are supported as of ICU 74. `UPGRADING` writes the class name `SpoofChecker`; the stub declares it as `Spoofchecker`.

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

Source: [UPGRADING L423-L426](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L423-L426)

### `Spoofchecker::getBidiSkeleton()`

`getBidiSkeleton()` returns the confusable skeleton of a string for a given text direction (`Spoofchecker::LTR` or `Spoofchecker::RTL`). Two strings are confusable in that direction when their bidi skeletons are identical. The method returns `false` for ill-formed UTF-8 and is supported as of ICU 74.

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

Source: [UPGRADING L427-L428](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L427-L428)

### `Spoofchecker::getSkeleton()`

`getSkeleton()` returns the confusable skeleton of a string. Strings that are confusable with each other have the same skeleton, so skeletons can be stored and compared later. The php-src test for the method states that the skeleton is derived from the confusable data only and not from the configuration of the checker. The method returns `false` for ill-formed UTF-8.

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

Source: [UPGRADING L429-L430](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L429-L430)

## IO

### Polling API (`Io\Poll`)

The polling API watches many I/O handles at once and reports which of them are ready. It is a common interface over the platform mechanisms epoll (Linux), kqueue (BSD, macOS), event ports (Solaris, illumos), WSAPoll (Windows) and poll (other POSIX systems); the backend is chosen automatically unless one is requested. An `Io\Poll\Context` holds the watched handles. `Context::add()` takes a handle (a `StreamPollHandle` wrapping a stream), the `Io\Poll\Event` cases to watch and optional user data, and returns an `Io\Poll\Watcher`. `Context::wait()` blocks until an event occurs or the `Time\Duration` timeout expires and returns the watchers that triggered. Every class of the API is described in `new-classes.md`.

The RFC text still shows `wait()` with separate seconds and microseconds parameters; in PHP 8.6.0 the timeout is a `?Time\Duration`, as the Duration RFC specifies.

```php
<?php
use Io\Poll\Backend;
use Io\Poll\Context;
use Io\Poll\Event;
use Time\Duration;

// A connected pair of local stream sockets.
[$reader, $writer] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
stream_set_blocking($reader, false);

$poll = new Context();                       // Backend::Auto picks the best backend
var_dump($poll->getBackend() !== Backend::Auto);

$handle = new StreamPollHandle($reader);
$watcher = $poll->add($handle, [Event::Read], ['name' => 'reader']);

// Nothing to read yet: a zero timeout returns immediately with no watchers.
var_dump(count($poll->wait(Duration::fromSeconds(0))));

fwrite($writer, 'ping');

foreach ($poll->wait(Duration::fromMilliseconds(500)) as $ready) {
    var_dump($ready === $watcher);
    var_dump($ready->getData());
    var_dump($ready->hasTriggered(Event::Read), $ready->hasTriggered(Event::Write));
    var_dump($ready->getTriggeredEvents());
    var_dump(fread($ready->getHandle()->getStream(), 8192));
}

// Watchers can be changed in place and removed.
$watcher->modifyEvents([Event::Read, Event::OneShot]);
$watcher->modifyData('new data');
var_dump($watcher->getWatchedEvents(), $watcher->getData());
$watcher->modify([Event::Read], null);

var_dump($handle->isValid(), $watcher->isActive());
$watcher->remove();
var_dump($watcher->isActive());
```

```text
bool(true)
int(0)
bool(true)
array(1) {
  ["name"]=>
  string(6) "reader"
}
bool(true)
bool(false)
array(1) {
  [0]=>
  enum(Io\Poll\Event::Read)
}
string(4) "ping"
array(2) {
  [0]=>
  enum(Io\Poll\Event::Read)
  [1]=>
  enum(Io\Poll\Event::OneShot)
}
string(8) "new data"
bool(true)
bool(true)
bool(false)
```

Source: [UPGRADING L433-L434](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L433-L434), RFC: <https://wiki.php.net/rfc/poll_api>

## JSON

### Error location in JSON error messages

The message returned by `json_last_error_msg()` and the message of `JsonException` now end with the position of the error, in the form ` near location <line>:<column>`. The suffix is added when the parser knows the line and column of the error (`ext/json/json.c`).

```php
<?php
$json = "{\n  \"name\": \"php\",\n  \"version\": 8.6,,\n}";

var_dump(json_decode($json));
var_dump(json_last_error_msg());

try {
    json_decode('[1, 2', flags: JSON_THROW_ON_ERROR);
} catch (JsonException $e) {
    var_dump($e->getMessage());
}
```

```text
NULL
string(31) "Syntax error near location 3:18"
string(30) "Syntax error near location 1:6"
```

Source: [UPGRADING L437-L438](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L437-L438)

## OpenSSL

### TLS session resumption for streams

TLS streams can save and resume sessions through new `ssl` stream context options. On the client, `session_new_cb` receives each new session as an `Openssl\Session` object, and `session_data` resumes a connection with a session saved earlier, which may come from another request after `export()` and `Openssl\Session::import()`. On the server, `session_cache`, `session_cache_size` and `session_timeout` control the internal cache, `session_id_context` is the server identifier that sessions are bound to, `session_new_cb`, `session_get_cb` and `session_remove_cb` implement an external session store, and `num_tickets` sets how many TLS 1.3 session tickets are issued. Whether a connection was resumed is reported in the `session_reused` key of the `crypto` array of `stream_get_meta_data()`.

The RFC text names the classes `OpenSSLSession` and `OpenSSLException`; in PHP 8.6.0 they are `Openssl\Session` and `Openssl\OpensslException`.

The example needs a certificate, so it creates a self-signed one in a temporary file and removes it at the end.

```php
<?php
// A throwaway self-signed certificate for the local TLS server.
$key = openssl_pkey_new(['private_key_type' => OPENSSL_KEYTYPE_EC, 'curve_name' => 'prime256v1']);
$certificate = openssl_csr_sign(openssl_csr_new(['commonName' => 'localhost'], $key), null, $key, 1);
openssl_x509_export($certificate, $certificatePem);
openssl_pkey_export($key, $keyPem);
$certificateFile = tempnam(sys_get_temp_dir(), 'tls');
file_put_contents($certificateFile, $certificatePem . $keyPem);

// TLS server on the loopback interface, started as a child process. It accepts two connections.
$serverCode = <<<'PHP'
$context = stream_context_create(['ssl' => [
    'local_cert' => $argv[1],
    'session_id_context' => 'docs-example',
    'session_cache' => true,
    'session_timeout' => 600,
]]);
$server = stream_socket_server('tls://127.0.0.1:0', $errno, $errstr, STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, $context);
echo stream_socket_get_name($server, false), "\n";
for ($i = 0; $i < 2; $i++) {
    $connection = @stream_socket_accept($server, 10);
    if ($connection) {
        fwrite($connection, "hello from server\n");
        fclose($connection);
    }
}
PHP;
$process = proc_open([PHP_BINARY, '-r', $serverCode, '--', $certificateFile], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

// First connection: full handshake. The callback receives the new session.
$session = null;
$context = stream_context_create(['ssl' => [
    'verify_peer' => false,
    'verify_peer_name' => false,
    'session_new_cb' => function ($stream, Openssl\Session $newSession) use (&$session): void {
        $session = $newSession;
    },
]]);
$first = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
echo trim(fgets($first)), "\n";
echo 'first connection resumed: ', var_export(stream_get_meta_data($first)['crypto']['session_reused'], true), "\n";
fclose($first);

// The session can be stored as PEM (or DER) text and restored later, for example in another request.
$stored = $session->export();
$restored = Openssl\Session::import($stored);

// Second connection: hand the stored session back with session_data.
$context = stream_context_create(['ssl' => [
    'verify_peer' => false,
    'verify_peer_name' => false,
    'session_data' => $restored,
]]);
$second = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
echo trim(fgets($second)), "\n";
echo 'second connection resumed: ', var_export(stream_get_meta_data($second)['crypto']['session_reused'], true), "\n";
fclose($second);

proc_close($process);
unlink($certificateFile);
```

```text
hello from server
first connection resumed: false
hello from server
second connection resumed: true
```

Source: [UPGRADING L441-L447](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L441-L447), RFC: <https://wiki.php.net/rfc/tls_session_resumption_api>

### TLS external PSK for streams: `psk_client_cb` and `psk_server_cb`

TLS streams can authenticate with an external pre-shared key (PSK). The client sets `psk_client_cb`, a callback that receives the stream and returns an `Openssl\Psk` holding the key and its identity. The server sets `psk_server_cb`, which receives the stream and the identity sent by the client and returns the `Openssl\Psk` for it, or `null` when it has no key for that identity. In TLS 1.3 `null` does not abort the handshake: it continues without the PSK, and fails when the server has no certificate to fall back on ([ext/openssl/xp_ssl.c L1998-L2000](https://github.com/php/php-src/blob/php-8.6.0/ext/openssl/xp_ssl.c#L1998-L2000)). The client callback must return a non-null identity. No certificate is needed. The php-src tests cover TLS 1.3 and TLS 1.2 (there with the `ciphers` option set to `PSK`).

```php
<?php
// TLS 1.3 server authenticated by a pre-shared key instead of a certificate,
// started as a child process on the loopback interface.
$serverCode = <<<'PHP'
$context = stream_context_create(['ssl' => [
    'crypto_method' => STREAM_CRYPTO_METHOD_TLSv1_3_SERVER,
    'psk_server_cb' => function ($stream, string $identity): ?Openssl\Psk {
        // Return the key for a known identity, or null for an unknown one.
        // This server has no certificate, so the handshake then fails.
        return $identity === 'docs-client' ? new Openssl\Psk(str_repeat("\x42", 32)) : null;
    },
]]);
$server = stream_socket_server('tls://127.0.0.1:0', $errno, $errstr, STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, $context);
echo stream_socket_get_name($server, false), "\n";
$connection = stream_socket_accept($server, 10);
fwrite($connection, "psk handshake ok\n");
fclose($connection);
PHP;
$process = proc_open([PHP_BINARY, '-r', $serverCode], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

$context = stream_context_create(['ssl' => [
    'crypto_method' => STREAM_CRYPTO_METHOD_TLSv1_3_CLIENT,
    'verify_peer' => false,
    'verify_peer_name' => false,
    'capture_peer_cert' => true,
    'psk_client_cb' => function ($stream): ?Openssl\Psk {
        return new Openssl\Psk(str_repeat("\x42", 32), 'docs-client');
    },
]]);
$client = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
echo fgets($client);
echo stream_get_meta_data($client)['crypto']['protocol'], "\n";

// No certificate was exchanged.
var_dump(isset(stream_context_get_params($client)['options']['ssl']['peer_certificate']));

fclose($client);
proc_close($process);
```

```text
psk handshake ok
TLSv1.3
bool(false)
```

Source: [UPGRADING L448-L449](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L448-L449)

### TLS 1.3 early data (0-RTT) for streams

A client can send application data together with the handshake of a resumed TLS 1.3 session. The client passes the data in the `early_data` context option next to `session_data`. The server allows it with `max_early_data` and receives it through the `early_data_cb` callback, which gets the stream and the data. The outcome is reported as `accepted`, `rejected` or `not_sent` in the `early_data` key of the `crypto` array of `stream_get_meta_data()`.

```php
<?php
// A throwaway self-signed certificate for the local TLS server.
$key = openssl_pkey_new(['private_key_type' => OPENSSL_KEYTYPE_EC, 'curve_name' => 'prime256v1']);
$certificate = openssl_csr_sign(openssl_csr_new(['commonName' => 'localhost'], $key), null, $key, 1);
openssl_x509_export($certificate, $certificatePem);
openssl_pkey_export($key, $keyPem);
$certificateFile = tempnam(sys_get_temp_dir(), 'tls');
file_put_contents($certificateFile, $certificatePem . $keyPem);

// TLS server that accepts early data, started as a child process on the loopback interface.
$serverCode = <<<'PHP'
$early = '';
$context = stream_context_create(['ssl' => [
    'local_cert' => $argv[1],
    'session_id_context' => 'docs-example',
    'max_early_data' => 16384,
    'early_data_cb' => function ($stream, string $data) use (&$early): void {
        $early .= $data;
    },
]]);
$server = stream_socket_server('tls://127.0.0.1:0', $errno, $errstr, STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, $context);
echo stream_socket_get_name($server, false), "\n";
for ($i = 0; $i < 2; $i++) {
    $early = '';
    $connection = @stream_socket_accept($server, 10);
    if ($connection) {
        $status = stream_get_meta_data($connection)['crypto']['early_data'];
        fwrite($connection, "server saw early data [$early], status $status\n");
        fclose($connection);
    }
}
PHP;
$process = proc_open([PHP_BINARY, '-r', $serverCode, '--', $certificateFile], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

// First connection: a full handshake that yields a resumable session.
$session = null;
$context = stream_context_create(['ssl' => [
    'verify_peer' => false,
    'verify_peer_name' => false,
    'session_new_cb' => function ($stream, Openssl\Session $newSession) use (&$session): void {
        $session = $newSession;
    },
]]);
$first = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
echo fgets($first);
fclose($first);

// Second connection: resume the session and send 0-RTT early data with the handshake.
$context = stream_context_create(['ssl' => [
    'verify_peer' => false,
    'verify_peer_name' => false,
    'session_data' => $session,
    'early_data' => 'ping-0rtt',
]]);
$second = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
echo fgets($second);
echo 'client status: ', stream_get_meta_data($second)['crypto']['early_data'], "\n";
fclose($second);

proc_close($process);
unlink($certificateFile);
```

```text
server saw early data [], status not_sent
server saw early data [ping-0rtt], status accepted
client status: accepted
```

Source: [UPGRADING L450-L454](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L450-L454)

## PDO_PGSQL

### `Pdo\Pgsql::ATTR_CHUNK_SIZE`

`Pdo\Pgsql::ATTR_CHUNK_SIZE` is the number of rows a statement fetches per chunk. A value of 1 or more puts the statement into the lazy fetch mode that `PDO::ATTR_PREFETCH => 0` selects, but delivers that many rows at a time. Setting `PDO::ATTR_PREFETCH` replaces the chunk size. A statement prepared with neither attribute uses the value set on the connection. The constant exists only when PHP is built against libpq 17 or later.

Requires the `pdo_pgsql` extension. The constant can be checked without a server:

```php
<?php
var_dump(defined('Pdo\Pgsql::ATTR_CHUNK_SIZE'));
var_dump(is_int(Pdo\Pgsql::ATTR_CHUNK_SIZE));
```

```text
bool(true)
bool(true)
```

Fetching in chunks needs a PostgreSQL server. For the statement below the php-src test `ext/pdo_pgsql/tests/chunk_size.phpt` expects `rowCount()` to report 4 for the first eight rows and 2 for the last two.

> Not executed: needs a running PostgreSQL server.

```php
<?php
$pdo = new PDO('pgsql:host=localhost;dbname=test', 'user', 'password');
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

// Fetch the result four rows at a time instead of buffering all ten rows.
$statement = $pdo->prepare('SELECT * FROM generate_series(1, 10)', [Pdo\Pgsql::ATTR_CHUNK_SIZE => 4]);
$statement->execute();

while ($row = $statement->fetch(PDO::FETCH_NUM)) {
    // While fetching unbuffered, rowCount() reports the size of the current chunk.
    echo $row[0], ' (chunk of ', $statement->rowCount(), " rows)\n";
}
```

Source: [UPGRADING L457-L462](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L457-L462)

## Phar

### `SplFileInfo::getMTime()` and `getPathname()` overrides in the `buildFrom` methods

The `buildFrom` family of Phar methods now calls `getMTime()` and `getPathname()` on `SplFileInfo` objects of user classes, so overriding these methods changes the timestamp and the name of the files that are added. `getMTime()` must return an `int` and `getPathname()` a `string`.

```php
<?php
class PublishedFileInfo extends SplFileInfo
{
    // The modification time stored in the archive.
    public function getMTime(): int|false
    {
        return 1_000_000_000;
    }

    // The path of the file that is added, and therefore its name in the archive.
    public function getPathname(): string
    {
        return str_replace('draft.txt', 'published.txt', parent::getPathname());
    }
}

$dir = sys_get_temp_dir() . '/phar-overrides-' . getmypid();
mkdir($dir . '/src', recursive: true);
file_put_contents($dir . '/src/draft.txt', 'draft text');
file_put_contents($dir . '/src/published.txt', 'published text');

// PharData is used so that the example runs with the default phar.readonly=1.
$archive = new PharData($dir . '/demo.tar');
$archive->buildFromIterator(
    new ArrayIterator([new PublishedFileInfo($dir . '/src/draft.txt')]),
    $dir
);

var_dump(isset($archive['src/draft.txt']), isset($archive['src/published.txt']));
var_dump($archive['src/published.txt']->getContent());
var_dump($archive['src/published.txt']->getMTime());

unset($archive);
array_map(unlink(...), [$dir . '/demo.tar', $dir . '/src/draft.txt', $dir . '/src/published.txt']);
rmdir($dir . '/src');
rmdir($dir);
```

```text
bool(false)
bool(true)
string(14) "published text"
int(1000000000)
```

Source: [UPGRADING L465-L467](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L465-L467)

## SNMP

### SNMPv3 security protocols `AES192`, `AES192C`, `AES256` and `AES256C`

`AES192`, `AES192C`, `AES256` and `AES256C` can be used as SNMPv3 security (privacy) protocols when the underlying Net-SNMP library supports them. The names are passed where `AES` and `AES128` were accepted before, for example to `SNMP::setSecurity()`.

Requires the `snmp` extension built against a Net-SNMP library with these protocols.

```php
<?php
// setSecurity() only configures the session; no packet is sent.
foreach (['AES192', 'AES192C', 'AES256', 'AES256C'] as $protocol) {
    $session = new SNMP(SNMP::VERSION_3, '127.0.0.1', 'monitor');
    echo $protocol, ': ';
    var_dump($session->setSecurity('authPriv', 'SHA', 'auth-passphrase', $protocol, 'priv-passphrase'));
    $session->close();
}

// The error message lists the protocols this build supports.
try {
    new SNMP(SNMP::VERSION_3, '127.0.0.1', 'monitor')->setSecurity('authPriv', 'SHA', 'auth-passphrase', 'AES512', 'priv-passphrase');
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
AES192: bool(true)
AES192C: bool(true)
AES256: bool(true)
AES256C: bool(true)
ValueError: Security protocol must be one of "DES", "AES256", "AES256C", "AES192", "AES192C", "AES128", or "AES"
```

Source: [UPGRADING L470-L472](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L470-L472), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#increase_the_number_of_snmpv3_security_protocols_supported>

### Resetting the MIB tree with `snmp_init_mib()`

The MIB tree is global state inside the Net-SNMP library. `snmp_init_mib()` re-initialises it and sets the directories that are searched when MIBs are loaded automatically; several directories are separated by colons. The RFC gives two uses: unloading MIBs read with `snmp_read_mib()`, and changing the search directories after the extension has started.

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

The RFC shows `snmp_init_mib()` without an argument to return to the default directories. In the PHP 8.6.0 build used here, calling it without an argument or with `null` ended the process with a segmentation fault (exit status 139); `ext/snmp/snmp.c` at the tag passes `ZSTR_VAL(mibdirs)` to the library without a null check.

Source: [UPGRADING L473-L475](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L473-L475), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#allow_the_snmp_mib_to_be_reset>

### MIB parsing and output controls for SNMP

More of the Net-SNMP parsing and output settings are available. Three functions change them for the procedural API: `snmp_set_mib_option()` (MIB parsing, `Snmp\Mib`), `snmp_set_output_option()` (boolean output options, `Snmp\Output`) and `snmp_set_string_output_format()` (`Snmp\StringOutput`). The `SNMP` class gets the boolean properties `$numeric_index`, `$numeric_timeticks`, `$extended_index`, `$dont_print_units`, `$escape_quotes` and `$print_hex_text`, which apply to the requests made through that object, and the methods `SNMP::setOidOutputFormat()` and `SNMP::setStringOutputFormat()`.

The examples in the RFC body use `snmp_set_output_format()` and `SNMP_*` integer constants. PHP 8.6.0 has the function names listed here, as the stub and the proposal list of the RFC show, and takes enums instead of the constants, as the stub and the errata of the RFC show. The errata still writes `snmp_set_output_format()`.

Requires the `snmp` extension. The functions return nothing:

```php
<?php
// MIB parsing options: tolerate MIB files that are not strictly standard.
var_dump(snmp_set_mib_option(Snmp\Mib::AllowUnderscores, true));
var_dump(snmp_set_mib_option(Snmp\Mib::CommentTerm, false));

// Output options for the procedural SNMP functions.
var_dump(snmp_set_output_option(Snmp\Output::NumericTimeticks, true));
var_dump(snmp_set_output_option(Snmp\Output::DontPrintUnits, true));

// How strings without display information are printed.
var_dump(snmp_set_string_output_format(Snmp\StringOutput::Ascii));

// Reset the MIB tree and set the directories searched when MIBs are auto-loaded.
var_dump(snmp_init_mib('/usr/share/snmp/mibs'));

// Every case is validated by the type system; a plain integer is rejected.
try {
    snmp_set_output_option(1, true);
} catch (TypeError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
NULL
NULL
NULL
NULL
NULL
NULL
TypeError: snmp_set_output_option(): Argument #1 ($option) must be of type Snmp\Output, int given
```

The object API inherits the current Net-SNMP output settings when the object is created; configuration or prior procedural setters can change these initial values ([ext/snmp/snmp.c L1260-L1275](https://github.com/php/php-src/blob/php-8.6.0/ext/snmp/snmp.c#L1260-L1275)):

```php
<?php
// Creating the object does not contact the host.
$session = new SNMP(SNMP::VERSION_2c, '127.0.0.1', 'public');

// The properties inherit Net-SNMP settings; all six are false in this unconfigured example.
foreach (['numeric_index', 'numeric_timeticks', 'extended_index', 'dont_print_units', 'escape_quotes', 'print_hex_text'] as $property) {
    echo $property, ': ', var_export($session->$property, true), "\n";
}

// They apply to the requests made through this object only.
$session->numeric_timeticks = true;
$session->dont_print_units = true;
var_dump($session->numeric_timeticks, $session->dont_print_units);

// Enum-based setters for the OID and string output formats.
var_dump($session->setOidOutputFormat(Snmp\OidOutput::Numeric));
var_dump($session->oid_output_format === SNMP_OID_OUTPUT_NUMERIC);
var_dump($session->setStringOutputFormat(Snmp\StringOutput::Hex));

$session->close();
```

```text
numeric_index: false
numeric_timeticks: false
extended_index: false
dont_print_units: false
escape_quotes: false
print_hex_text: false
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
```

Source: [UPGRADING L476-L482](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L476-L482), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026#implement_more_mib_parsing_and_value_output_controls>

## SOAP

### `keep_headers` option of `SoapClient`

When a `SoapClient` imports a WSDL from a host other than the original one, it removes the `Authorization`, `Proxy-Authorization` and `Cookie` headers from that request by default. The new `keep_headers` key in the options array of `SoapClient::__construct()` lists the headers that are kept. The names are compared case-insensitively, and only these three names have an effect.

Requires the `soap` extension.

```php
<?php
ini_set('soap.wsdl_cache_enabled', '0');

// Two HTTP servers on the loopback interface, started as child processes.
// The first serves a WSDL whose <import> points at the second, which reports
// the credential headers it received and answers with a minimal WSDL.
$importServerCode = <<<'PHP'
$server = stream_socket_server('tcp://127.0.0.1:0');
echo stream_socket_get_name($server, false), "\n";
$wsdl = '<?xml version="1.0" encoding="utf-8"?>
<definitions xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/" xmlns="http://schemas.xmlsoap.org/wsdl/">
  <portType name="demoPortType" />
  <binding name="demoBinding" type="demoPortType" />
  <service name="demoService">
    <port name="demoPort" binding="demoBinding"><soap:address location="http://127.0.0.1/" /></port>
  </service>
</definitions>';
for ($i = 0; $i < 2; $i++) {
    $connection = stream_socket_accept($server, 10);
    $request = '';
    while (!str_contains($request, "\r\n\r\n") && !feof($connection)) {
        $request .= fread($connection, 8192);
    }
    preg_match_all('/^(?:Authorization|Proxy-Authorization|Cookie):.*$/mi', $request, $matches);
    echo json_encode(array_map('trim', $matches[0])), "\n";
    fwrite($connection, "HTTP/1.1 200 OK\r\nContent-Type: text/xml\r\nContent-Length: " . strlen($wsdl) . "\r\nConnection: close\r\n\r\n" . $wsdl);
    fclose($connection);
}
PHP;

$wsdlServerCode = <<<'PHP'
$server = stream_socket_server('tcp://127.0.0.1:0');
echo stream_socket_get_name($server, false), "\n";
$wsdl = '<?xml version="1.0" encoding="utf-8"?>
<definitions xmlns="http://schemas.xmlsoap.org/wsdl/">
  <import location="http://' . $argv[1] . '/imported.wsdl"/>
</definitions>';
for ($i = 0; $i < 2; $i++) {
    $connection = stream_socket_accept($server, 10);
    $request = '';
    while (!str_contains($request, "\r\n\r\n") && !feof($connection)) {
        $request .= fread($connection, 8192);
    }
    fwrite($connection, "HTTP/1.1 200 OK\r\nContent-Type: text/xml\r\nContent-Length: " . strlen($wsdl) . "\r\nConnection: close\r\n\r\n" . $wsdl);
    fclose($connection);
}
PHP;

$importServer = proc_open([PHP_BINARY, '-r', $importServerCode], [1 => ['pipe', 'w']], $importPipes);
$importAddress = trim(fgets($importPipes[1]));
$wsdlServer = proc_open([PHP_BINARY, '-r', $wsdlServerCode, '--', $importAddress], [1 => ['pipe', 'w']], $wsdlPipes);
$wsdlAddress = trim(fgets($wsdlPipes[1]));

$context = stream_context_create(['http' => [
    'header' => "Authorization: Bearer secret-token\r\nProxy-Authorization: Basic cHJveHk=\r\nCookie: session=abc",
]]);

// Default: all three headers are removed when the import goes to another host.
new SoapClient("http://$wsdlAddress/service.wsdl", ['stream_context' => $context]);
echo 'default:      ', trim(fgets($importPipes[1])), "\n";

// keep_headers: the named headers are sent to the other host as well.
new SoapClient("http://$wsdlAddress/service.wsdl", [
    'stream_context' => $context,
    'keep_headers' => ['Authorization', 'Cookie'],
]);
echo 'keep_headers: ', trim(fgets($importPipes[1])), "\n";

proc_close($wsdlServer);
proc_close($importServer);
```

```text
default:      []
keep_headers: ["Authorization: Bearer secret-token","Cookie: session=abc"]
```

Source: [UPGRADING L485-L490](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L485-L490)

## Standard

### `pack()` and `unpack()`: `<` and `>` endianness modifiers for integers

The integer format codes `s`, `S`, `l`, `L`, `q` and `Q` accept a modifier directly after the code: `<` for little endian, `>` for big endian. This makes signed integers with a fixed byte order available, which had no format code before. On the unsigned codes the modifiers give the same bytes as the existing fixed-order codes (`v`/`n`, `V`/`N`, `P`/`J`). A repeater follows the modifier (`s<2`). Modifiers are also supported on `f` and `d`, as described below; other codes, including those with inherent endianness, reject a modifier with `ValueError`.

```php
<?php
// Signed integers with an explicit byte order: "<" is little endian, ">" is big endian.
echo bin2hex(pack('s<', -2)), ' ', bin2hex(pack('s>', -2)), "\n";
echo bin2hex(pack('l<', -16909060)), ' ', bin2hex(pack('l>', -16909060)), "\n";
echo bin2hex(pack('q<', -2)), ' ', bin2hex(pack('q>', -2)), "\n";

// On the unsigned codes the modifiers match the existing fixed-order codes.
var_dump(pack('S<', 258) === pack('v', 258), pack('S>', 258) === pack('n', 258));
var_dump(pack('L<', 258) === pack('V', 258), pack('L>', 258) === pack('N', 258));
var_dump(pack('Q<', 258) === pack('P', 258), pack('Q>', 258) === pack('J', 258));

// The repeater follows the modifier; unpack() accepts the same syntax.
$data = pack('s<2l>', 258, -2, -16909060);
var_dump(unpack('s<2short/l>long', $data));

foreach (['a<', 'v<', 'N>'] as $format) {
    try {
        pack($format, 1);
    } catch (ValueError $e) {
        echo $e->getMessage(), "\n";
    }
}
```

```text
feff fffe
fcfcfdfe fefdfcfc
feffffffffffffff fffffffffffffffe
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
array(3) {
  ["short1"]=>
  int(258)
  ["short2"]=>
  int(-2)
  ["long"]=>
  int(-16909060)
}
Endianness modifier is not supported for format code 'a'
Endianness modifier '<' cannot be applied to format code 'v' which already has inherent endianness
Endianness modifier '>' cannot be applied to format code 'N' which already has inherent endianness
```

Source: [UPGRADING L493-L495](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L493-L495), RFC: <https://wiki.php.net/rfc/pack-unpack-endianness-signed-integers-support>

### `pack()` and `unpack()`: `<` and `>` endianness modifiers for float and double

The floating-point format codes `f` (float) and `d` (double) accept the same `<` and `>` modifiers. `f<` and `f>` are equivalent to the existing codes `g` and `G`, `d<` and `d>` to `e` and `E`. Codes that already have a fixed byte order reject the modifier with a `ValueError`.

```php
<?php
echo bin2hex(pack('f<', 1.5)), ' ', bin2hex(pack('f>', 1.5)), "\n";
echo bin2hex(pack('d<', 1.5)), ' ', bin2hex(pack('d>', 1.5)), "\n";

// Equivalent to the existing fixed-order codes g/G (float) and e/E (double).
var_dump(pack('f<', 3.14) === pack('g', 3.14), pack('f>', 3.14) === pack('G', 3.14));
var_dump(pack('d<', 3.14) === pack('e', 3.14), pack('d>', 3.14) === pack('E', 3.14));

var_dump(unpack('f>single/d<double', pack('f>d<', 0.5, 2.71828)));

try {
    pack('g<', 3.14);
} catch (ValueError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
0000c03f 3fc00000
000000000000f83f 3ff8000000000000
bool(true)
bool(true)
bool(true)
bool(true)
array(2) {
  ["single"]=>
  float(0.5)
  ["double"]=>
  float(2.71828)
}
Endianness modifier '<' cannot be applied to format code 'g' which already has inherent endianness
```

Source: [UPGRADING L496-L498](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L496-L498), RFC: <https://wiki.php.net/rfc/pack-unpack-float-endianness-modifier>

## Streams

### Stream errors API: `error_mode`, `error_store` and `error_handler`

Stream errors can be handled as structured data. Three options under the `stream` key of a stream context control this:

- `error_mode` takes a `StreamErrorMode` case: `Error` (default, the usual warnings and notices), `Exception` (a `StreamException` is thrown for terminating errors) or `Silent` (no error output).
- `error_store` takes a `StreamErrorStore` case and selects which errors are kept for `stream_last_errors()`: `Auto` (default), `None`, `NonTerminating`, `Terminating` or `All`. With `Auto` nothing is stored in `Error` mode, non-terminating errors are stored in `Exception` mode and all errors in `Silent` mode.
- `error_handler` is a callback `function (array $errors): void` that receives the `StreamError` objects of an operation. It is called in every error mode.

Silent mode suppresses diagnostics handled by the new API; PHP 8.6.0 can still emit an unknown-wrapper warning. See the [StreamErrorMode example](new-classes.md#streamerrormode-enum).

A terminating error is one that prevents the operation from completing, such as a file that cannot be opened. Each `StreamError` carries a `StreamErrorCode`, the message, the wrapper name, the severity and the terminating flag. The options cannot be set on the default context: `stream_context_set_default()` throws `ValueError` for them. The RFC also adds an optional `$context` parameter to `stream_select()`, `stream_copy_to_stream()`, `stream_socket_pair()` and `stream_is_local()`.

Exception mode:

```php
<?php
$context = stream_context_create([
    'stream' => ['error_mode' => StreamErrorMode::Exception],
]);

try {
    fopen('/nonexistent/file.txt', 'r', false, $context);
} catch (StreamException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
    foreach ($e->getErrors() as $error) {
        var_dump($error);
    }
}
```

```text
StreamException: Failed to open stream: No such file or directory
object(StreamError)#3 (5) {
  ["code"]=>
  enum(StreamErrorCode::OpenFailed)
  ["message"]=>
  string(48) "Failed to open stream: No such file or directory"
  ["wrapperName"]=>
  string(9) "plainfile"
  ["severity"]=>
  int(2)
  ["terminating"]=>
  bool(true)
}
```

Silent mode with stored errors, read through `stream_last_errors()` and removed with `stream_clear_errors()`:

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

An error handler:

```php
<?php
$log = [];

$context = stream_context_create([
    'stream' => [
        'error_mode' => StreamErrorMode::Silent,
        'error_handler' => function (array $errors) use (&$log): void {
            foreach ($errors as $error) {
                $log[] = $error->wrapperName . ': ' . $error->code->name;
            }
        },
    ],
]);

foreach (['/nonexistent/a.txt', '/nonexistent/b.txt'] as $file) {
    fopen($file, 'r', false, $context);
}
var_dump($log);

// The error options cannot be set on the default context.
try {
    stream_context_set_default(['stream' => ['error_mode' => StreamErrorMode::Exception]]);
} catch (ValueError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
array(2) {
  [0]=>
  string(21) "plainfile: OpenFailed"
  [1]=>
  string(21) "plainfile: OpenFailed"
}
ValueError: Stream error handling options cannot be set on the default context
```

Source: [UPGRADING L501-L504](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L501-L504), RFC: <https://wiki.php.net/rfc/stream_errors>

### `filter.max_filter_count` stream context option for `php://filter`

The context option `max_filter_count` under the `filter` key limits the number of filters in a `php://filter` URL. When it is set and the URL would add more filters, opening the stream fails with a warning. A negative value disables the check. The RFC introduces the limit against attacks that turn a file inclusion or file read into code execution through long generated filter chains.

```php
<?php
$url = 'php://filter/string.toupper|string.rot13/resource=data://text/plain,hello';

// Two filters, no limit configured: allowed.
var_dump(file_get_contents($url));

// Two filters with a limit of one: the stream cannot be opened.
$context = stream_context_create(['filter' => ['max_filter_count' => 1]]);
var_dump(file_get_contents($url, false, $context));

// A negative value disables the check.
$context = stream_context_create(['filter' => ['max_filter_count' => -1]]);
$many = 'php://filter/' . implode('|', array_fill(0, 20, 'string.rot13')) . '/resource=data://text/plain,hello';
var_dump(file_get_contents($many, false, $context));
```

```text
string(5) "URYYB"

Warning: file_get_contents(): Failed to open stream: too many filters in Standard input code on line 9
bool(false)
string(5) "hello"
```

Without the option, a URL with more than 16 filters still opens in 8.6.0 but raises a deprecation. That deprecation belongs to section 4 of `UPGRADING`; it is shown here because it explains the default of 16.

```php
<?php
// 17 filters and no "filter.max_filter_count" option.
$url = 'php://filter/' . implode('|', array_fill(0, 17, 'string.rot13')) . '/resource=data://text/plain,hello';
var_dump(file_get_contents($url));
```

```text
Deprecated: Using more than 16 filters in a php://filter URL is deprecated, set this limit using the stream context option max_filter_count, or use stream_filter_append in Standard input code on line 4
string(5) "uryyb"
```

Source: [UPGRADING L505-L509](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L505-L509), RFC: <https://wiki.php.net/rfc/limit-maximum-number-of-filter-chains>

### `so_reuseaddr` stream socket context option

The `socket` context option `so_reuseaddr` makes it possible to disable address reuse (`SO_REUSEADDR`) on a stream socket. On Windows, disabling it explicitly uses `SO_EXCLUSIVEADDRUSE`.

The example reads the option back with the `sockets` extension.

```php
<?php
// The sockets extension is used only to read the option back.
function option($stream, int $level, int $name)
{
    return socket_get_option(socket_import_stream($stream), $level, $name);
}

function server(array $socketOptions = [])
{
    return stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr,
        STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, stream_context_create(['socket' => $socketOptions]));
}

// SO_REUSEADDR is set on server sockets by default ...
var_dump(option(server(), SOL_SOCKET, SO_REUSEADDR) !== 0);

// ... and can now be turned off.
var_dump(option(server(['so_reuseaddr' => false]), SOL_SOCKET, SO_REUSEADDR) !== 0);
```

```text
bool(true)
bool(false)
```

Source: [UPGRADING L510-L512](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L510-L512)

### `so_keepalive`, `tcp_keepidle`, `tcp_keepintvl` and `tcp_keepcnt` stream socket context options

Four `socket` context options set the keepalive behaviour of a stream socket: `so_keepalive` turns keepalive on, and `tcp_keepidle`, `tcp_keepintvl` and `tcp_keepcnt` set the corresponding TCP keepalive socket options.

The example reads the options back with the `sockets` extension.

```php
<?php
// The sockets extension is used only to read the option back.
function option($stream, int $level, int $name)
{
    return socket_get_option(socket_import_stream($stream), $level, $name);
}

function server(array $socketOptions = [])
{
    return stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr,
        STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, stream_context_create(['socket' => $socketOptions]));
}

$server = server([
    'so_keepalive' => true,
    'tcp_keepidle' => 60,
    'tcp_keepintvl' => 10,
    'tcp_keepcnt' => 5,
]);

var_dump(option($server, SOL_SOCKET, SO_KEEPALIVE) !== 0);
var_dump(option($server, SOL_TCP, TCP_KEEPIDLE));
var_dump(option($server, SOL_TCP, TCP_KEEPINTVL));
var_dump(option($server, SOL_TCP, TCP_KEEPCNT));

// The options work on client sockets too.
$client = stream_socket_client('tcp://' . stream_socket_get_name($server, false), $errno, $errstr, 5,
    STREAM_CLIENT_CONNECT, stream_context_create(['socket' => ['so_keepalive' => true, 'tcp_keepidle' => 30]]));
var_dump(option($client, SOL_SOCKET, SO_KEEPALIVE) !== 0, option($client, SOL_TCP, TCP_KEEPIDLE));

// Without the option keepalive stays off.
var_dump(option(server(), SOL_SOCKET, SO_KEEPALIVE) !== 0);
```

```text
bool(true)
int(60)
int(10)
int(5)
bool(true)
int(30)
bool(false)
```

Source: [UPGRADING L513-L515](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L513-L515)

### `so_linger` stream socket context option

The `socket` context option `so_linger` sets `SO_LINGER` on TCP sockets. A positive value enables lingering for that many seconds; zero or a negative value disables it. Values above 65535 are clamped, because the linger time is an unsigned short on some platforms.

The example reads the option back with the `sockets` extension.

```php
<?php
// The sockets extension is used only to read the option back.
function option($stream, int $level, int $name)
{
    return socket_get_option(socket_import_stream($stream), $level, $name);
}

function server(array $socketOptions = [])
{
    return stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr,
        STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, stream_context_create(['socket' => $socketOptions]));
}

// A positive value enables lingering for that many seconds.
var_dump(option(server(['so_linger' => 10]), SOL_SOCKET, SO_LINGER));

// Zero (or a negative value) disables it.
var_dump(option(server(['so_linger' => 0]), SOL_SOCKET, SO_LINGER));

// Values above 65535 are clamped.
var_dump(option(server(['so_linger' => 100000]), SOL_SOCKET, SO_LINGER)['l_linger']);
```

```text
array(2) {
  ["l_onoff"]=>
  int(1)
  ["l_linger"]=>
  int(10)
}
array(2) {
  ["l_onoff"]=>
  int(0)
  ["l_linger"]=>
  int(0)
}
int(65535)
```

Source: [UPGRADING L516-L519](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L516-L519)

### `so_rcvbuf` and `so_sndbuf` stream socket context options

The `socket` context options `so_rcvbuf` and `so_sndbuf` set the receive and send buffer sizes in bytes (`SO_RCVBUF`, `SO_SNDBUF`) on TCP and UDP sockets. The value must be an integer between 1 and 2147483647; any other value makes the stream creation fail. The operating system may round, cap or otherwise adjust the size and may stop sizing that buffer automatically, so the size read back can differ from the one requested.

The example reads the options back with the `sockets` extension.

```php
<?php
// The sockets extension is used only to read the option back.
function option($stream, int $level, int $name)
{
    return socket_get_option(socket_import_stream($stream), $level, $name);
}

function server(array $socketOptions = [])
{
    return stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr,
        STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, stream_context_create(['socket' => $socketOptions]));
}

$server = server(['so_rcvbuf' => 65536, 'so_sndbuf' => 65536]);

// The operating system may adjust the size, so only check the lower bound.
var_dump(option($server, SOL_SOCKET, SO_RCVBUF) >= 65536);
var_dump(option($server, SOL_SOCKET, SO_SNDBUF) >= 65536);

// UDP sockets accept the options as well.
$udp = stream_socket_server('udp://127.0.0.1:0', $errno, $errstr, STREAM_SERVER_BIND,
    stream_context_create(['socket' => ['so_rcvbuf' => 32768]]));
var_dump(option($udp, SOL_SOCKET, SO_RCVBUF) >= 32768);

// A value outside 1..2147483647 makes stream creation fail.
$failed = @stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr,
    STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, stream_context_create(['socket' => ['so_sndbuf' => 0]]));
var_dump($failed, $errstr);
```

```text
bool(true)
bool(true)
bool(true)
bool(false)
string(57) "so_sndbuf context option must be between 1 and 2147483647"
```

Source: [UPGRADING L520-L526](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L520-L526)

### `stream_select()` on filtered streams

Streams with a filter attached can be cast to a file descriptor for `stream_select()`.

```php
<?php
$file = fopen('php://temp', 'r+');
fwrite($file, 'SGVsbG8gV29ybGQ=');
stream_filter_append($file, 'convert.base64-decode');
rewind($file);

$read = [$file];
$write = null;
$except = null;

var_dump(stream_select($read, $write, $except, 0));
var_dump(fread($file, 1024));
```

```text
int(1)
string(11) "Hello World"
```

Source: [UPGRADING L527-L527](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L527-L527)

### `write_seek_mode` stream filter parameter

Write filters accept a `write_seek_mode` parameter that defines what a seek on the stream does to the filter. It is passed in the filter parameter array, with the key `write_seek_mode` and one of three string values: `preserve` (seeks are accepted and the filter state is kept; this is also the behaviour without the parameter), `reset` (only a seek to the start position is accepted) or `strict` (every seek fails). Any other value raises a warning and the filter is not created.

`UPGRADING` names the bz2, iconv, zlib and string stream filters. At the tag the parameter is read by the `bzip2.*` and `zlib.*` filters, the iconv filter and the `convert.*` filters of `ext/standard/filters.c`. In a test run `string.toupper` accepted any value and did not restrict seeking.

```php
<?php
function deflate_stream(string $mode)
{
    $fp = fopen('php://memory', 'w+');
    stream_filter_append($fp, 'zlib.deflate', STREAM_FILTER_WRITE, ['write_seek_mode' => $mode]);
    fwrite($fp, 'first message');
    return $fp;
}

foreach (['preserve', 'reset', 'strict'] as $mode) {
    echo $mode, ': seek to start ';
    var_dump(@fseek(deflate_stream($mode), 0, SEEK_SET));
    echo $mode, ': seek to offset 5 ';
    var_dump(@fseek(deflate_stream($mode), 5, SEEK_SET));
}

// Without "@" the failed seek reports why.
fseek(deflate_stream('reset'), 5, SEEK_SET);

// Any other value is rejected and the filter is not created.
var_dump(stream_filter_append(fopen('php://memory', 'w+'), 'zlib.deflate', STREAM_FILTER_WRITE, ['write_seek_mode' => 'rewind']));
```

```text
preserve: seek to start int(0)
preserve: seek to offset 5 int(0)
reset: seek to start int(0)
reset: seek to offset 5 int(-1)
strict: seek to start int(-1)
strict: seek to offset 5 int(-1)

Warning: fseek(): Stream filter zlib.deflate is seekable only to start position in Standard input code on line 18

Warning: stream_filter_append(): "write_seek_mode" filter parameter must be one of "preserve", "reset", or "strict" in Standard input code on line 21

Warning: stream_filter_append(): Unable to create or locate filter "zlib.deflate" in Standard input code on line 21
bool(false)
```

Source: [UPGRADING L528-L531](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L528-L531)

## URI

### `Uri\Rfc3986\Uri::getUriType()` and `Uri\WhatWg\Url::isSpecialScheme()`

`getUriType()` returns the kind of RFC 3986 URI reference as a case of the new enum `Uri\Rfc3986\UriType`: `Uri` (starts with a scheme), `AbsolutePathReference` (starts with one slash), `RelativePathReference` (starts without a slash) or `NetworkPathReference` (starts with `//`). `isSpecialScheme()` tells whether a WHATWG URL uses one of the special schemes `http`, `https`, `ftp`, `file`, `ws` and `wss`, which have their own parsing and serialisation rules.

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

Source: [UPGRADING L534-L535](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L534-L535), RFC: <https://wiki.php.net/rfc/uri_followup#uri_type_detection>

### `Uri\Rfc3986\Uri::getHostType()` and `Uri\WhatWg\Url::getHostType()`

Both methods return the kind of the host component, or `null` when the URI has no host. `Uri\Rfc3986\Uri::getHostType()` returns a case of `Uri\Rfc3986\UriHostType`: `IpV4`, `IpV6`, `IpVFuture` or `RegisteredName`. `Uri\WhatWg\Url::getHostType()` returns a case of `Uri\WhatWg\UrlHostType`: `IpV4`, `IpV6`, `Domain`, `Opaque` or `Empty`.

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

Source: [UPGRADING L536-L537](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L536-L537), RFC: <https://wiki.php.net/rfc/uri_followup#host_type_detection>

### `Uri\Rfc3986\UriBuilder` and `Uri\WhatWg\UrlBuilder`

The builders create a URI from its components with a fluent API, without first parsing a valid URI and without creating a new object for every changed component as the `with*()` methods do. Each setter validates its component as far as that is possible in isolation and throws on malformed input; constraints that depend on several components are checked by `build()`. `build()` optionally resolves the result against a base URI, and `reset()` clears the builder for reuse.

```php
<?php
use Uri\InvalidUriException;
use Uri\Rfc3986\UriBuilder;

$builder = new UriBuilder()
    ->setScheme('https')
    ->setUserInfo('user:pass')
    ->setHost('example.com')
    ->setPort(8080)
    ->setPath('/foo/bar')
    ->setQuery('a=1&b=2')
    ->setFragment('section1');

$uri = $builder->build();
var_dump($uri::class, $uri->toRawString());

// reset() clears every component, so the builder can be reused.
var_dump($builder->reset()->setPath('/only/a/path')->build()->toRawString());

// A relative reference can be resolved against a base URI while building.
$base = new Uri\Rfc3986\Uri('https://example.com/docs/');
var_dump(new UriBuilder()->setPath('guide')->setQuery('page=2')->build($base)->toRawString());

// A component is validated when it is set ...
try {
    new UriBuilder()->setScheme('http%80');
} catch (InvalidUriException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

// ... and the combination of components is validated by build().
try {
    new UriBuilder()->setScheme('https')->setUserInfo('user:pass')->build();
} catch (InvalidUriException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(15) "Uri\Rfc3986\Uri"
string(59) "https://user:pass@example.com:8080/foo/bar?a=1&b=2#section1"
string(12) "/only/a/path"
string(37) "https://example.com/docs/guide?page=2"
Uri\InvalidUriException: The specified scheme is malformed
Uri\InvalidUriException: Cannot set a userinfo without having a host
```

`Uri\WhatWg\UrlBuilder` has separate setters for user name and password, and `build()` can report soft validation errors through a by-reference argument:

```php
<?php
use Uri\WhatWg\Url;
use Uri\WhatWg\UrlBuilder;

$builder = new UrlBuilder()
    ->setScheme('https')
    ->setUsername('user')
    ->setPassword('pass')
    ->setHost('example.com')
    ->setPort(8080)
    ->setPath('/foo/bar')
    ->setQuery('a=1&b=2')
    ->setFragment('section1');

$url = $builder->build();
var_dump($url instanceof Url, $url->toAsciiString());

// reset() clears every component, so the builder can be reused.
$softErrors = null;
$url = $builder->reset()->setScheme('https')->setHost('example.com')->setPath('/a b')->build(null, $softErrors);
var_dump($url->toAsciiString(), $softErrors);

// A WHATWG URL always needs a scheme.
try {
    new UrlBuilder()->setHost('example.com')->build();
} catch (Uri\WhatWg\InvalidUrlException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
bool(true)
string(59) "https://user:pass@example.com:8080/foo/bar?a=1&b=2#section1"
string(25) "https://example.com/a%20b"
array(1) {
  [0]=>
  object(Uri\WhatWg\UrlValidationError)#3 (3) {
    ["context"]=>
    string(2) " b"
    ["type"]=>
    enum(Uri\WhatWg\UrlValidationErrorType::InvalidUrlUnit)
    ["failure"]=>
    bool(false)
  }
}
Uri\WhatWg\InvalidUrlException: The specified scheme is malformed
```

Source: [UPGRADING L538-L539](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L538-L539), RFC: <https://wiki.php.net/rfc/uri_followup#uri_building>

### `Uri\WhatWg\url_percent_encode()`

Percent-encoding depends on the URL component: different characters have to be encoded in a path, a query or a fragment. `Uri\WhatWg\url_percent_encode()` encodes a string with the percent-encode set selected by a case of the enum `Uri\WhatWg\UrlPercentEncodingMode`. The RFC describes the function as infallible and adds no decoding counterpart.

The RFC also proposes `Uri\Rfc3986\uri_percent_encode()`. That function is not in the stub at the tag, is not listed in `UPGRADING`, and does not exist in PHP 8.6.0, as the last line of the example shows.

```php
<?php
use Uri\WhatWg\UrlPercentEncodingMode;
use function Uri\WhatWg\url_percent_encode;

$input = "a/b c?d=e&f#g'h@i:{j}";

foreach (UrlPercentEncodingMode::cases() as $mode) {
    printf("%-12s %s\n", $mode->name, url_percent_encode($input, $mode));
}

// Encode one path segment, then use it in a URL.
$segment = url_percent_encode('reports/2026 Q4', UrlPercentEncodingMode::PathSegment);
echo new Uri\WhatWg\Url('https://example.com/files/' . $segment)->toAsciiString(), "\n";

var_dump(function_exists('Uri\Rfc3986\uri_percent_encode'));
```

```text
Username     a%2Fb%20c%3Fd%3De&f%23g'h%40i%3A%7Bj%7D
Password     a%2Fb%20c%3Fd%3De&f%23g'h%40i%3A%7Bj%7D
OpaqueHost   a/b c?d=e&f#g'h@i:{j}
Path         a/b%20c%3Fd=e&f%23g'h@i:%7Bj%7D
OpaquePath   a/b c?d=e&f#g'h@i:{j}
PathSegment  a%2Fb%20c%3Fd=e&f%23g'h@i:%7Bj%7D
Query        a/b%20c?d=e&f%23g'h@i:{j}
SpecialQuery a/b%20c?d=e&f%23g%27h@i:{j}
FormQuery    a%2Fb+c%3Fd%3De%26f%23g%27h%40i%3A%7Bj%7D
Fragment     a/b%20c?d=e&f#g'h@i:{j}
https://example.com/files/reports%2F2026%20Q4
bool(false)
```

Source: [UPGRADING L540-L541](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L540-L541), RFC: <https://wiki.php.net/rfc/uri_followup#percent-encoding_support>
