# New classes, interfaces and enums in PHP 8.6.0

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This file covers section 7, "New Classes and Interfaces", of the `UPGRADING` file at the tag, in the order `UPGRADING` uses. Each declaration block is copied from the stub file named above it, with doc comments and blank lines removed; a declaration block is not a runnable example. `UNKNOWN` in a declaration is the stub's placeholder for a value that the C code supplies.

Every example was executed on PHP 8.6.0 and is followed by the output of that run. Scripts were passed to `php` on standard input, so messages name the file `Standard input code`. An example that could not be executed is marked `Not executed` and has no output block.

## Date

### `Time\Duration`

`Time\Duration` represents a span of elapsed time with nanosecond precision, independent of calendars and time zones. It is a final readonly class: the value is exposed as the properties `$seconds`, `$nanoseconds` and `$negative`, and every operation returns a new object. Instances are created with the named constructors `fromSeconds()`, `fromNanoseconds()`, `fromMicroseconds()`, `fromMilliseconds()`, `fromMinutes()`, `fromHours()` and `fromIso8601DurationString()`; the constructor is private. The arithmetic methods are `add()`, `sub()`, `multiplyBy()`, `divideBy()`, `negate()` and `absolute()`. Durations are ordered with `Duration::compare()` and with the comparison operators; the RFC overloads no other operator.

The RFC gives the limits: the largest magnitude is 9223372035999999999 nanoseconds (roughly 292 years), `divideBy()` truncates fractional nanoseconds, and `$negative` is `false` for a zero duration.

Declaration (`ext/date/time.stub.php`):

```php
namespace Time;

final readonly class Duration
{
    public readonly int $seconds;
    public readonly int $nanoseconds;
    public readonly bool $negative;

    private function __construct() {}
    public function __unserialize(array $data): void {}
    public static function fromSeconds(int $seconds, int $nanoseconds = 0): Duration {}
    public static function fromNanoseconds(int $nanoseconds): Duration {}
    public static function fromMicroseconds(int $microseconds): Duration {}
    public static function fromMilliseconds(int $milliseconds): Duration {}
    public static function fromMinutes(int $minutes): Duration {}
    public static function fromHours(int $hours): Duration {}
    public static function fromIso8601DurationString(string $specification): Duration {}
    public function negate(): Duration {}
    public function absolute(): Duration {}
    public function add(Duration $duration): Duration {}
    public function sub(Duration $duration): Duration {}
    public function multiplyBy(int $factor): Duration {}
    public function divideBy(int $divisor): Duration {}
    public static function compare(Duration $a, Duration $b): int {}
}
```

```php
<?php
use Time\Duration;

function show(Duration $d): string
{
    return sprintf('%s%d.%09d s', $d->negative ? '-' : '+', $d->seconds, $d->nanoseconds);
}

// Named constructors, one per unit.
echo show(Duration::fromSeconds(1, 500_000_000)), "\n";
echo show(Duration::fromNanoseconds(1_500_000_000)), "\n";
echo show(Duration::fromMicroseconds(250)), "\n";
echo show(Duration::fromMilliseconds(500)), "\n";
echo show(Duration::fromMinutes(2)), "\n";
echo show(Duration::fromHours(1)), "\n";
echo show(Duration::fromIso8601DurationString('PT1H1M1S')), "\n";

// Arithmetic returns new objects; the class is readonly.
$oneSecond = Duration::fromSeconds(1);
$half = $oneSecond->divideBy(2);
echo show($oneSecond->add($half)), "\n";
echo show($half->sub($oneSecond)), "\n";
echo show(Duration::fromMilliseconds(100)->multiplyBy(2 ** 5)), "\n";
echo show(Duration::fromHours(1)->negate()), "\n";
echo show(Duration::fromHours(1)->negate()->absolute()), "\n";

// Comparison: the static method and the comparison operators.
var_dump(Duration::compare($half, $oneSecond));
var_dump($half < $oneSecond, Duration::fromMilliseconds(1000) == $oneSecond);

$durations = [$oneSecond, Duration::fromHours(1)->negate(), $half];
usort($durations, Duration::compare(...));
echo implode(', ', array_map(show(...), $durations)), "\n";

var_dump($oneSecond);
```

```text
+1.500000000 s
+1.500000000 s
+0.000250000 s
+0.500000000 s
+120.000000000 s
+3600.000000000 s
+3661.000000000 s
+1.500000000 s
-0.500000000 s
+3.200000000 s
-3600.000000000 s
+3600.000000000 s
int(-1)
bool(true)
bool(true)
-3600.000000000 s, +0.500000000 s, +1.000000000 s
object(Time\Duration)#2 (3) {
  ["seconds"]=>
  int(1)
  ["nanoseconds"]=>
  int(0)
  ["negative"]=>
  bool(false)
}
```

Invalid arguments throw `ValueError`, a zero divisor throws `DivisionByZeroError`, and unparsable or out-of-range values throw `Time\TimeException`:

```php
<?php
use Time\Duration;
use Time\TimeException;

$attempts = [
    'negative seconds' => fn () => Duration::fromSeconds(-1),
    'nanoseconds out of range' => fn () => Duration::fromSeconds(0, 1_000_000_000),
    'date part in ISO 8601 string' => fn () => Duration::fromIso8601DurationString('P1D'),
    'unparsable ISO 8601 string' => fn () => Duration::fromIso8601DurationString('PT0.1S'),
    'overflow' => fn () => Duration::fromHours(PHP_INT_MAX),
    'negative factor' => fn () => Duration::fromSeconds(1)->multiplyBy(-1),
    'zero divisor' => fn () => Duration::fromSeconds(1)->divideBy(0),
    'direct instantiation' => fn () => new Duration(),
];

foreach ($attempts as $label => $attempt) {
    try {
        $attempt();
        echo $label, ": no error\n";
    } catch (Throwable $e) {
        echo $label, ': ', $e::class, ': ', $e->getMessage(), "\n";
    }
}

var_dump(get_parent_class(TimeException::class));
var_dump(new TimeException('custom') instanceof Exception);
```

```text
negative seconds: ValueError: Time\Duration::fromSeconds(): Argument #1 ($seconds) must be greater than or equal to 0
nanoseconds out of range: ValueError: Time\Duration::fromSeconds(): Argument #2 ($nanoseconds) must be less than 1_000_000_000
date part in ISO 8601 string: Time\TimeException: The ISO 8601 duration string may only contain the time (T) aspect
unparsable ISO 8601 string: Time\TimeException: The ISO 8601 duration string could not be parsed
overflow: Time\TimeException: The maximum representable range is 9_223_372_035 seconds (roughly 292 years)
negative factor: ValueError: Time\Duration::multiplyBy(): Argument #1 ($factor) must be greater than or equal to 0
zero divisor: DivisionByZeroError: Division by zero
direct instantiation: Error: Call to private Time\Duration::__construct() from global scope
string(9) "Exception"
bool(true)
```

Source: [UPGRADING L898-L899](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L898-L899), RFC: <https://wiki.php.net/rfc/duration_class>

### `Time\TimeException`

`Time\TimeException` is the exception class of the `Time` namespace and extends `Exception`. `Time\Duration` throws it when an ISO 8601 duration string cannot be parsed or contains a date part, and when a value or the result of an operation is outside the representable range.

Declaration (`ext/date/time.stub.php`):

```php
namespace Time;

class TimeException extends \Exception { }
```

```php
<?php
use Time\Duration;
use Time\TimeException;

var_dump(get_parent_class(TimeException::class));

foreach ([
    'date part in the string' => fn () => Duration::fromIso8601DurationString('P1D'),
    'unparsable string' => fn () => Duration::fromIso8601DurationString('one hour'),
    'out of range' => fn () => Duration::fromHours(PHP_INT_MAX),
    'overflow in arithmetic' => fn () => Duration::fromSeconds(9_223_372_035)->multiplyBy(2),
] as $label => $attempt) {
    try {
        $attempt();
        echo $label, ": no exception\n";
    } catch (TimeException $e) {
        echo $label, ': ', $e->getMessage(), "\n";
    }
}
```

```text
string(9) "Exception"
date part in the string: The ISO 8601 duration string may only contain the time (T) aspect
unparsable string: The ISO 8601 duration string could not be parsed
out of range: The maximum representable range is 9_223_372_035 seconds (roughly 292 years)
overflow in arithmetic: The maximum representable range is 9_223_372_035 seconds (roughly 292 years)
```

Source: [UPGRADING L900-L901](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L900-L901), RFC: <https://wiki.php.net/rfc/duration_class>

## Intl

### `IntlNumberRangeFormatter`

`IntlNumberRangeFormatter` formats a range of two numbers for a locale. An instance is created with `createFromSkeleton()` from an ICU number skeleton, a locale, a collapse mode and an identity fallback; the constructor is private. The `COLLAPSE_*` constants decide whether parts shared by both ends, such as the unit, are written once or twice. The `IDENTITY_FALLBACK_*` constants decide what is printed when both ends format to the same text. `getErrorCode()` and `getErrorMessage()` return the last ICU error. `UPGRADING` states that the class is supported as of ICU 63.

Declaration (`ext/intl/rangeformatter/rangeformatter.stub.php`, the branch for ICU 63 and later):

```php
final class IntlNumberRangeFormatter {
    public const int COLLAPSE_AUTO = UNKNOWN;
    public const int COLLAPSE_NONE = UNKNOWN;
    public const int COLLAPSE_UNIT = UNKNOWN;
    public const int COLLAPSE_ALL = UNKNOWN;
    public const int IDENTITY_FALLBACK_SINGLE_VALUE = UNKNOWN;
    public const int IDENTITY_FALLBACK_APPROXIMATELY_OR_SINGLE_VALUE = UNKNOWN;
    public const int IDENTITY_FALLBACK_APPROXIMATELY = UNKNOWN;
    public const int IDENTITY_FALLBACK_RANGE = UNKNOWN;

    private function __construct() {}
    public static function createFromSkeleton(string $skeleton, string $locale, int $collapse, int $identityFallback): IntlNumberRangeFormatter {}
    public function format(float|int $start, float|int $end): string {}
    public function getErrorCode(): int {}
    public function getErrorMessage(): string {}
}
```

Requires the `intl` extension (ICU 76.1 in the run below).

```php
<?php
function show(string $text): void
{
    // ICU inserts narrow and non-breaking spaces; print them as plain spaces.
    echo str_replace(["\u{202F}", "\u{00A0}", "\u{2009}"], ' ', $text), "\n";
}

$formatter = IntlNumberRangeFormatter::createFromSkeleton(
    'measure-unit/length-meter',
    'en_US',
    IntlNumberRangeFormatter::COLLAPSE_AUTO,
    IntlNumberRangeFormatter::IDENTITY_FALLBACK_APPROXIMATELY,
);
show($formatter->format(1.1, 2.2));
show($formatter->format(5, 5));          // identical ends: the identity fallback applies

// COLLAPSE_NONE repeats the unit on both ends.
$formatter = IntlNumberRangeFormatter::createFromSkeleton(
    'measure-unit/length-meter',
    'en_US',
    IntlNumberRangeFormatter::COLLAPSE_NONE,
    IntlNumberRangeFormatter::IDENTITY_FALLBACK_RANGE,
);
show($formatter->format(100, 200));
show($formatter->format(5, 5));

// Any number skeleton and locale can be used.
$formatter = IntlNumberRangeFormatter::createFromSkeleton(
    'currency/EUR',
    'de_DE',
    IntlNumberRangeFormatter::COLLAPSE_AUTO,
    IntlNumberRangeFormatter::IDENTITY_FALLBACK_SINGLE_VALUE,
);
show($formatter->format(3, 5));
var_dump($formatter->getErrorCode(), $formatter->getErrorMessage());

// The constructor is private.
try {
    new IntlNumberRangeFormatter();
} catch (Error $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

// An invalid skeleton is reported by an exception.
try {
    IntlNumberRangeFormatter::createFromSkeleton('no-such-token', 'en_US', IntlNumberRangeFormatter::COLLAPSE_AUTO, IntlNumberRangeFormatter::IDENTITY_FALLBACK_RANGE);
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
1.1–2.2 m
~5 m
100 m – 200 m
5 m – 5 m
3,00–5,00 €
int(0)
string(12) "U_ZERO_ERROR"
Error: Call to private IntlNumberRangeFormatter::__construct() from global scope
IntlException: IntlNumberRangeFormatter::createFromSkeleton(): Failed to create the number skeleton
```

Source: [UPGRADING L904-L904](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L904-L904), [UPGRADING L413-L422](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L413-L422)

## OpenSSL

### `Openssl\OpensslException`

`Openssl\OpensslException` extends `Exception` and is declared in the `Openssl` namespace next to `Openssl\Session` and `Openssl\Psk`. `Openssl\Session::import()` throws it for data that is not a valid TLS session, in the PEM and in the DER format. The RFC names the class `OpenSSLException` and also lists it for `export()` and for failures to serialise or unserialise a session.

Declaration (`ext/openssl/openssl.stub.php`):

```php
namespace Openssl;

class OpensslException extends Exception
{
}
```

The parent class is the global `\Exception`.

```php
<?php
var_dump(get_parent_class(Openssl\OpensslException::class));

try {
    Openssl\Session::import('not a session');
} catch (Openssl\OpensslException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

try {
    Openssl\Session::import('not a session', OPENSSL_ENCODING_DER);
} catch (Openssl\OpensslException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(9) "Exception"
Openssl\OpensslException: Failed to import session data
Openssl\OpensslException: Failed to import session data
```

Source: [UPGRADING L907-L907](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L907-L907), RFC: <https://wiki.php.net/rfc/tls_session_resumption_api>

### `Openssl\Session`

`Openssl\Session` represents a TLS session that can be stored and used to resume a later connection. An object is obtained from the `session_new_cb` stream context callback, from `Openssl\Session::import()` or by unserialising; `new Openssl\Session()` throws an `Error`. `export()` and `import()` use PEM by default (`OPENSSL_ENCODING_PEM`) and DER when `OPENSSL_ENCODING_DER` is passed. The object is passed back through the `session_data` context option to resume, and a server returns one from `session_get_cb`. The readonly property `$id` holds the session ID, and the getters expose protocol, cipher, timeout, creation time and ticket information.

The RFC text calls the class `OpenSSLSession`; `UPGRADING` and the stub use `Openssl\Session`.

Declaration (`ext/openssl/openssl.stub.php`):

```php
namespace Openssl;

final class Session
{
    public readonly string $id;

    public function export(int $format = OPENSSL_ENCODING_PEM): string {}
    public static function import(string $data, int $format = OPENSSL_ENCODING_PEM): Session {}
    public function isResumable(): bool {}
    public function getTimeout(): int {}
    public function getCreatedAt(): int {}
    public function getProtocol(): ?string {}
    public function getCipher(): ?string {}
    public function hasTicket(): bool {}
    public function getTicketLifetimeHint(): ?int {}
    public function __serialize(): array {}
    public function __unserialize(array $data): void {}
}
```

The example obtains a real session from a TLS server that it starts as a child process on the loopback interface, with a self-signed certificate in a temporary file.

```php
<?php
// A throwaway self-signed certificate and a one-connection TLS server on the
// loopback interface (child process), only to obtain a real session object.
$key = openssl_pkey_new(['private_key_type' => OPENSSL_KEYTYPE_EC, 'curve_name' => 'prime256v1']);
$certificate = openssl_csr_sign(openssl_csr_new(['commonName' => 'localhost'], $key), null, $key, 1);
openssl_x509_export($certificate, $certificatePem);
openssl_pkey_export($key, $keyPem);
$certificateFile = tempnam(sys_get_temp_dir(), 'tls');
file_put_contents($certificateFile, $certificatePem . $keyPem);

$serverCode = <<<'PHP'
$context = stream_context_create(['ssl' => ['local_cert' => $argv[1], 'session_id_context' => 'docs-example']]);
$server = stream_socket_server('tls://127.0.0.1:0', $errno, $errstr, STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, $context);
echo stream_socket_get_name($server, false), "\n";
$connection = stream_socket_accept($server, 10);
fwrite($connection, "hello\n");
fclose($connection);
PHP;
$process = proc_open([PHP_BINARY, '-r', $serverCode, '--', $certificateFile], [1 => ['pipe', 'w']], $pipes);
$address = trim(fgets($pipes[1]));

$session = null;
$context = stream_context_create(['ssl' => [
    'verify_peer' => false,
    'verify_peer_name' => false,
    'session_new_cb' => function ($stream, Openssl\Session $newSession) use (&$session): void {
        $session = $newSession;
    },
]]);
$client = stream_socket_client("tls://$address", $errno, $errstr, 10, STREAM_CLIENT_CONNECT, $context);
fgets($client);
fclose($client);
proc_close($process);
unlink($certificateFile);

// Inspection.
var_dump($session::class);
var_dump(strlen($session->id) > 0);
var_dump($session->getProtocol());
var_dump(is_string($session->getCipher()));
var_dump($session->isResumable(), $session->hasTicket());
var_dump($session->getTimeout());
var_dump(is_int($session->getTicketLifetimeHint()));
var_dump(abs($session->getCreatedAt() - time()) < 60);

// Export and import: PEM is the default, DER is the compact binary form.
$pem = $session->export();
var_dump(strtok($pem, "\n"));
$der = $session->export(OPENSSL_ENCODING_DER);
var_dump(Openssl\Session::import($pem)->id === $session->id);
var_dump(Openssl\Session::import($der, OPENSSL_ENCODING_DER)->id === $session->id);

// serialize() and unserialize() are supported as well.
var_dump(unserialize(serialize($session))->id === $session->id);

// Invalid input raises Openssl\OpensslException; the class cannot be instantiated directly.
try {
    Openssl\Session::import('not a session');
} catch (Openssl\OpensslException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
try {
    new Openssl\Session();
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(15) "Openssl\Session"
bool(true)
string(7) "TLSv1.3"
bool(true)
bool(true)
bool(true)
int(7200)
bool(true)
bool(true)
string(38) "-----BEGIN SSL SESSION PARAMETERS-----"
bool(true)
bool(true)
bool(true)
Openssl\OpensslException: Failed to import session data
Error: Cannot directly construct Openssl\Session, use Openssl\Session::import() or TLS session callbacks
```

Source: [UPGRADING L908-L909](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L908-L909), RFC: <https://wiki.php.net/rfc/tls_session_resumption_api>

### `Openssl\Psk`

`Openssl\Psk` holds a TLS pre-shared key and, optionally, its identity. The `psk_client_cb` and `psk_server_cb` stream context callbacks return it: the client callback must supply an identity, the server callback returns the key for the identity it was given. Both properties are readonly. The constructor throws `ValueError` for an empty key, a key longer than `Openssl\Psk::MAX_PSK_LEN` bytes or an identity longer than `Openssl\Psk::MAX_IDENTITY_LEN` bytes.

Declaration (`ext/openssl/openssl.stub.php`):

```php
namespace Openssl;

final class Psk
{
    public const int MAX_PSK_LEN = UNKNOWN;
    public const int MAX_IDENTITY_LEN = UNKNOWN;

    public readonly string $psk;
    public readonly ?string $identity;

    public function __construct(string $psk, ?string $identity = null) {}
}
```

```php
<?php
use Openssl\Psk;

$psk = new Psk(random_bytes(32), 'client-1');
var_dump(strlen($psk->psk), $psk->identity);

// The identity is optional (a server callback returns only the key).
var_dump(new Psk(random_bytes(32))->identity);

var_dump(Psk::MAX_PSK_LEN, Psk::MAX_IDENTITY_LEN);

// Both properties are readonly.
try {
    $psk->identity = 'other';
} catch (Error $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

foreach ([
    'empty key' => fn () => new Psk(''),
    'oversized key' => fn () => new Psk(str_repeat('k', Psk::MAX_PSK_LEN + 1)),
    'oversized identity' => fn () => new Psk('key', str_repeat('i', Psk::MAX_IDENTITY_LEN + 1)),
] as $label => $attempt) {
    try {
        $attempt();
        echo $label, ": accepted\n";
    } catch (Throwable $e) {
        echo $label, ': ', $e::class, ': ', $e->getMessage(), "\n";
    }
}
```

```text
int(32)
string(8) "client-1"
NULL
int(256)
int(128)
Error: Cannot modify readonly property Openssl\Psk::$identity
empty key: ValueError: Openssl\Psk::__construct(): Argument #1 ($psk) must not be empty
oversized key: ValueError: Openssl\Psk::__construct(): Argument #1 ($psk) must not exceed 256 bytes
oversized identity: ValueError: Openssl\Psk::__construct(): Argument #2 ($identity) must not exceed 128 bytes
```

Source: [UPGRADING L910-L910](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L910-L910), [UPGRADING L448-L449](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L448-L449)

## SNMP

### `Snmp\Mib` enum

`Snmp\Mib` lists the MIB parsing options that `snmp_set_mib_option()` switches on or off: `AllowUnderscores`, `CommentTerm` and `Replace`. It is a unit enum without backing values.

Declaration (`ext/snmp/snmp.stub.php`):

```php
namespace Snmp;

enum Mib
{
    case AllowUnderscores;
    case CommentTerm;
    case Replace;
}
```

Requires the `snmp` extension.

```php
<?php
echo implode(', ', array_map(fn (Snmp\Mib $case) => $case->name, Snmp\Mib::cases())), "\n";

// Used by snmp_set_mib_option().
var_dump(snmp_set_mib_option(Snmp\Mib::Replace, true));
var_dump(Snmp\Mib::Replace instanceof UnitEnum, Snmp\Mib::Replace instanceof BackedEnum);
```

```text
AllowUnderscores, CommentTerm, Replace
NULL
bool(true)
bool(false)
```

Source: [UPGRADING L913-L913](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L913-L913), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026>

### `Snmp\OidOutput` enum

`Snmp\OidOutput` lists the output formats for object identifiers: `Suffix`, `Module`, `Full`, `Numeric`, `Ucd` and `None`. `SNMP::setOidOutputFormat()` takes a case of this enum, and `snmp_set_oid_output_format()` accepts one in addition to the `SNMP_OID_OUTPUT_*` integers.

Declaration (`ext/snmp/snmp.stub.php`):

```php
namespace Snmp;

enum OidOutput
{
    case Suffix;
    case Module;
    case Full;
    case Numeric;
    case Ucd;
    case None;
}
```

Requires the `snmp` extension.

```php
<?php
echo implode(', ', array_map(fn (Snmp\OidOutput $case) => $case->name, Snmp\OidOutput::cases())), "\n";

// Used by SNMP::setOidOutputFormat() ...
$session = new SNMP(SNMP::VERSION_2c, '127.0.0.1', 'public');
var_dump($session->setOidOutputFormat(Snmp\OidOutput::Numeric));
var_dump($session->oid_output_format === SNMP_OID_OUTPUT_NUMERIC);
$session->close();

// ... and accepted by snmp_set_oid_output_format() next to the SNMP_OID_OUTPUT_* integers.
var_dump(snmp_set_oid_output_format(Snmp\OidOutput::Full));
```

```text
Suffix, Module, Full, Numeric, Ucd, None
bool(true)
bool(true)
bool(true)
```

Source: [UPGRADING L914-L914](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L914-L914), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026>

### `Snmp\Output` enum

`Snmp\Output` lists the boolean output options that `snmp_set_output_option()` switches on or off: `NumericIndex`, `EnumPrint`, `EscapeQuotes`, `QuickPrint`, `NumericTimeticks`, `HexText`, `DontPrintUnits` and `ExtendedIndex`.

Declaration (`ext/snmp/snmp.stub.php`):

```php
namespace Snmp;

enum Output
{
    case NumericIndex;
    case EnumPrint;
    case EscapeQuotes;
    case QuickPrint;
    case NumericTimeticks;
    case HexText;
    case DontPrintUnits;
    case ExtendedIndex;
}
```

Requires the `snmp` extension.

```php
<?php
echo implode(', ', array_map(fn (Snmp\Output $case) => $case->name, Snmp\Output::cases())), "\n";

// Used by snmp_set_output_option().
var_dump(snmp_set_output_option(Snmp\Output::ExtendedIndex, true));
var_dump(snmp_set_output_option(Snmp\Output::ExtendedIndex, false));
```

```text
NumericIndex, EnumPrint, EscapeQuotes, QuickPrint, NumericTimeticks, HexText, DontPrintUnits, ExtendedIndex
NULL
NULL
```

Source: [UPGRADING L915-L915](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L915-L915), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026>

### `Snmp\StringOutput` enum

`Snmp\StringOutput` lists the output formats for string values: `Guess`, `Ascii` and `Hex`. It is the argument of `snmp_set_string_output_format()` and of `SNMP::setStringOutputFormat()`.

Declaration (`ext/snmp/snmp.stub.php`):

```php
namespace Snmp;

enum StringOutput
{
    case Guess;
    case Ascii;
    case Hex;
}
```

Requires the `snmp` extension.

```php
<?php
echo implode(', ', array_map(fn (Snmp\StringOutput $case) => $case->name, Snmp\StringOutput::cases())), "\n";

// Used by snmp_set_string_output_format() and SNMP::setStringOutputFormat().
var_dump(snmp_set_string_output_format(Snmp\StringOutput::Ascii));

$session = new SNMP(SNMP::VERSION_2c, '127.0.0.1', 'public');
var_dump($session->setStringOutputFormat(Snmp\StringOutput::Hex));
$session->close();
```

```text
Guess, Ascii, Hex
NULL
bool(true)
```

Source: [UPGRADING L916-L916](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L916-L916), RFC: <https://wiki.php.net/rfc/snmp_improvements_2026>

## Sodium

The four state classes below exist only when PHP is built against a libsodium that provides the XOF API; the stub declares them under `#ifdef crypto_xof_shake128_STATEBYTES`, and the `NEWS` file names libsodium 1.0.21. Each class is final, has no methods and is marked not serialisable in the stub. An object is created by the matching `_init()` function and passed to the `_update()` and `_squeeze()` functions. None of the examples was executed; they follow the php-src tests `ext/sodium/tests/crypto_xof_shake128.phpt`, `crypto_xof_shake256.phpt` and `crypto_xof_turboshake.phpt`.

### `SodiumCryptoXofShake128State`

`SodiumCryptoXofShake128State` is the state object of the streaming SHAKE128 API. `sodium_crypto_xof_shake128_init()` returns it, `sodium_crypto_xof_shake128_update()` absorbs data into it and `sodium_crypto_xof_shake128_squeeze()` reads output from it.

Declaration (`ext/sodium/libsodium.stub.php`):

```php
final class SodiumCryptoXofShake128State {
}
```

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$state = sodium_crypto_xof_shake128_init();
var_dump($state instanceof SodiumCryptoXofShake128State);

sodium_crypto_xof_shake128_update($state, 'abc');
var_dump(bin2hex(sodium_crypto_xof_shake128_squeeze($state, 16)));
var_dump(bin2hex(sodium_crypto_xof_shake128_squeeze($state, 16)));   // continues the output stream
```

Source: [UPGRADING L919-L919](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L919-L919)

### `SodiumCryptoXofShake256State`

`SodiumCryptoXofShake256State` is the state object of the streaming SHAKE256 API, returned by `sodium_crypto_xof_shake256_init()` and used by `sodium_crypto_xof_shake256_update()` and `sodium_crypto_xof_shake256_squeeze()`.

Declaration (`ext/sodium/libsodium.stub.php`):

```php
final class SodiumCryptoXofShake256State {
}
```

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$state = sodium_crypto_xof_shake256_init();
var_dump($state instanceof SodiumCryptoXofShake256State);

sodium_crypto_xof_shake256_update($state, 'abc');
var_dump(bin2hex(sodium_crypto_xof_shake256_squeeze($state, 16)));
var_dump(bin2hex(sodium_crypto_xof_shake256_squeeze($state, 16)));   // continues the output stream
```

Source: [UPGRADING L920-L920](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L920-L920)

### `SodiumCryptoXofTurboshake128State`

`SodiumCryptoXofTurboshake128State` is the state object of the streaming TurboSHAKE128 API, returned by `sodium_crypto_xof_turboshake128_init()` and used by `sodium_crypto_xof_turboshake128_update()` and `sodium_crypto_xof_turboshake128_squeeze()`.

Declaration (`ext/sodium/libsodium.stub.php`):

```php
final class SodiumCryptoXofTurboshake128State {
}
```

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$state = sodium_crypto_xof_turboshake128_init();
var_dump($state instanceof SodiumCryptoXofTurboshake128State);

sodium_crypto_xof_turboshake128_update($state, 'abc');
var_dump(bin2hex(sodium_crypto_xof_turboshake128_squeeze($state, 16)));
var_dump(bin2hex(sodium_crypto_xof_turboshake128_squeeze($state, 16)));   // continues the output stream
```

Source: [UPGRADING L921-L921](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L921-L921)

### `SodiumCryptoXofTurboshake256State`

`SodiumCryptoXofTurboshake256State` is the state object of the streaming TurboSHAKE256 API, returned by `sodium_crypto_xof_turboshake256_init()` and used by `sodium_crypto_xof_turboshake256_update()` and `sodium_crypto_xof_turboshake256_squeeze()`.

Declaration (`ext/sodium/libsodium.stub.php`):

```php
final class SodiumCryptoXofTurboshake256State {
}
```

> Not executed: needs libsodium 1.0.21 or later, which the PHP 8.6.0 builds used to run the examples do not have.

```php
<?php
$state = sodium_crypto_xof_turboshake256_init();
var_dump($state instanceof SodiumCryptoXofTurboshake256State);

sodium_crypto_xof_turboshake256_update($state, 'abc');
var_dump(bin2hex(sodium_crypto_xof_turboshake256_squeeze($state, 16)));
var_dump(bin2hex(sodium_crypto_xof_turboshake256_squeeze($state, 16)));   // continues the output stream
```

Source: [UPGRADING L922-L922](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L922-L922)

## Standard

### `SortDirection` enum

`SortDirection` is a global enum with the cases `Ascending` and `Descending`. The RFC adds it as one always-available, type-safe way to express a sort direction, in place of integer constants, `'ASC'`/`'DESC'` strings and boolean flags. It is an unbacked enum, because there is no single canonical scalar form; code maps it to the value it needs with `match`.

Declaration (`ext/standard/basic_functions.stub.php`):

```php
enum SortDirection {
    case Ascending;
    case Descending;
}
```

```php
<?php
function order_by(string $column, SortDirection $direction = SortDirection::Ascending): string
{
    return $column . ' ' . match ($direction) {
        SortDirection::Ascending => 'ASC',
        SortDirection::Descending => 'DESC',
    };
}

var_dump(SortDirection::cases());
var_dump(order_by('created_at', SortDirection::Descending));
var_dump(SortDirection::Ascending instanceof UnitEnum, SortDirection::Ascending instanceof BackedEnum);
```

```text
array(2) {
  [0]=>
  enum(SortDirection::Ascending)
  [1]=>
  enum(SortDirection::Descending)
}
string(15) "created_at DESC"
bool(true)
bool(false)
```

Source: [UPGRADING L925-L926](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L925-L926), RFC: <https://wiki.php.net/rfc/sort_direction_enum>

### `StreamError`

`StreamError` describes one error of a stream operation. It is a final readonly class with five properties: `$code` (a `StreamErrorCode` case), `$message`, `$wrapperName` (the stream wrapper that reported the error), `$severity` (an `E_*` level) and `$terminating` (whether the error stopped the operation). Objects are returned by `stream_last_errors()` and `StreamException::getErrors()` and passed to the `error_handler` callback of a stream context.

The RFC text also lists a `?string $param` property; the stub at the tag and PHP 8.6.0 do not have it.

Declaration (`main/streams/stream_errors.stub.php`):

```php
final readonly class StreamError
{
    public StreamErrorCode $code;
    public string $message;
    public string $wrapperName;
    public int $severity;
    public bool $terminating;
}
```

```php
<?php
$context = stream_context_create(['stream' => ['error_mode' => StreamErrorMode::Silent]]);
fopen('/nonexistent/file.txt', 'r', false, $context);

[$error] = stream_last_errors();
var_dump($error);

// The class is final and readonly.
try {
    $error->message = 'changed';
} catch (Error $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
object(StreamError)#2 (5) {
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
Error: Cannot modify readonly property StreamError::$message
```

Source: [UPGRADING L927-L927](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L927-L927), RFC: <https://wiki.php.net/rfc/stream_errors>

### `StreamException`

`StreamException` extends `Exception` and is thrown for terminating stream errors when the stream context option `error_mode` is `StreamErrorMode::Exception`. `getErrors()` returns the `StreamError` objects of the failed operation, with the primary error first.

Declaration (`main/streams/stream_errors.stub.php`):

```php
class StreamException extends Exception
{
    private array $errors = [];

    public function getErrors(): array {}
}
```

```php
<?php
$context = stream_context_create(['stream' => ['error_mode' => StreamErrorMode::Exception]]);

try {
    file_get_contents('/nonexistent/file.txt', false, $context);
} catch (StreamException $e) {
    var_dump($e instanceof Exception);
    var_dump($e->getMessage());
    foreach ($e->getErrors() as $error) {
        echo $error::class, ' ', $error->code->name, ' terminating=', var_export($error->terminating, true), "\n";
    }
}
```

```text
bool(true)
string(48) "Failed to open stream: No such file or directory"
StreamError OpenFailed terminating=true
```

Source: [UPGRADING L928-L928](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L928-L928), RFC: <https://wiki.php.net/rfc/stream_errors>

### `StreamErrorStore` enum

`StreamErrorStore` is the value of the `error_store` stream context option and selects which errors are kept for `stream_last_errors()`: `Auto`, `None`, `NonTerminating`, `Terminating` or `All`. `Auto` depends on the error mode: nothing is stored in `Error` mode, non-terminating errors in `Exception` mode, and all errors in `Silent` mode.

Declaration (`main/streams/stream_errors.stub.php`):

```php
enum StreamErrorStore
{
    case Auto;
    case None;
    case NonTerminating;
    case Terminating;
    case All;
}
```

The table printed by the example shows how many errors are stored after a failed `fopen()`, which is a terminating error, for each store setting and error mode.

```php
<?php
// Number of errors kept for stream_last_errors() after a failed fopen(),
// which is a terminating error.
function stored(StreamErrorMode $mode, StreamErrorStore $store): int
{
    stream_clear_errors();
    $context = stream_context_create(['stream' => ['error_mode' => $mode, 'error_store' => $store]]);
    try {
        @fopen('/nonexistent/file.txt', 'r', false, $context);
    } catch (StreamException) {
    }
    return count(stream_last_errors());
}

foreach (StreamErrorStore::cases() as $store) {
    printf("%-14s Error=%d Exception=%d Silent=%d\n", $store->name,
        stored(StreamErrorMode::Error, $store),
        stored(StreamErrorMode::Exception, $store),
        stored(StreamErrorMode::Silent, $store));
}
```

```text
Auto           Error=0 Exception=0 Silent=1
None           Error=0 Exception=0 Silent=0
NonTerminating Error=0 Exception=0 Silent=0
Terminating    Error=1 Exception=1 Silent=1
All            Error=1 Exception=1 Silent=1
```

Source: [UPGRADING L929-L929](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L929-L929), RFC: <https://wiki.php.net/rfc/stream_errors>

### `StreamErrorMode` enum

`StreamErrorMode` is the value of the `error_mode` stream context option. `Error` is the default and reports stream errors as the usual warnings and notices. `Exception` throws a `StreamException` for terminating errors. `Silent` suppresses the error output, so that errors are only available through `stream_last_errors()` or an `error_handler`.

Declaration (`main/streams/stream_errors.stub.php`):

```php
enum StreamErrorMode
{
    case Error;
    case Exception;
    case Silent;
}
```

```php
<?php
function attempt(StreamErrorMode $mode): void
{
    echo $mode->name, " mode:\n";
    $context = stream_context_create(['stream' => ['error_mode' => $mode]]);
    try {
        var_dump(fopen('/nonexistent/file.txt', 'r', false, $context));
    } catch (StreamException $e) {
        echo 'StreamException: ', $e->getMessage(), "\n";
    }
}

attempt(StreamErrorMode::Silent);
attempt(StreamErrorMode::Exception);
attempt(StreamErrorMode::Error);
```

```text
Silent mode:
bool(false)
Exception mode:
StreamException: Failed to open stream: No such file or directory
Error mode:

Warning: fopen(): Failed to open stream: No such file or directory in Standard input code on line 7
bool(false)
```

The RFC describes `Silent` as suppressing all error output. On PHP 8.6.0 the warning for an unknown stream wrapper was still printed in `Silent` mode:

```php
<?php
$context = stream_context_create(['stream' => ['error_mode' => StreamErrorMode::Silent]]);

// A missing file: nothing is printed.
var_dump(fopen('/nonexistent/file.txt', 'r', false, $context));

// An unknown wrapper: this warning is printed even in Silent mode.
var_dump(fopen('nosuchwrapper://x', 'r', false, $context));
echo stream_last_errors()[0]->code->name, "\n";
```

```text
bool(false)

Warning: fopen(): Unable to find the wrapper "nosuchwrapper" - did you forget to enable it when you configured PHP? in Standard input code on line 8
bool(false)
OpenFailed
```

Source: [UPGRADING L930-L930](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L930-L930), RFC: <https://wiki.php.net/rfc/stream_errors>

### `StreamErrorCode` enum

`StreamErrorCode` classifies stream errors. Every `StreamError` carries one case in its `$code` property, which lets code branch on the kind of error instead of parsing the message. The stub groups the cases into general, I/O, file system, wrapper and protocol, filter, cast, network, encoding, resource, locking and userspace stream errors. PHP 8.6.0 has 78 cases; the stub contains the cases `AcceptFailed` and `TimeOut`, which the case list in the RFC text does not have.

Declaration (`main/streams/stream_errors.stub.php`, comments kept as in the stub):

```php
enum StreamErrorCode
{
    /* General errors */
    case None;
    case Generic;

    /* I/O operation errors */
    case ReadFailed;
    case WriteFailed;
    case SeekFailed;
    case SeekNotSupported;
    case FlushFailed;
    case TruncateFailed;
    case ConnectFailed;
    case BindFailed;
    case ListenFailed;
    case AcceptFailed;
    case NotWritable;
    case NotReadable;

    /* File system operations */
    case Disabled;
    case NotFound;
    case PermissionDenied;
    case AlreadyExists;
    case InvalidPath;
    case PathTooLong;
    case OpenFailed;
    case CreateFailed;
    case DupFailed;
    case UnlinkFailed;
    case RenameFailed;
    case MkdirFailed;
    case RmdirFailed;
    case StatFailed;
    case MetaFailed;
    case ChmodFailed;
    case ChownFailed;
    case CopyFailed;
    case TouchFailed;
    case InvalidMode;
    case InvalidMeta;
    case ModeNotSupported;
    case Readonly;
    case RecursionDetected;

    /* Wrapper/protocol operations */
    case NotImplemented;
    case NoOpener;
    case PersistentNotSupported;
    case WrapperNotFound;
    case WrapperDisabled;
    case ProtocolUnsupported;
    case WrapperRegistrationFailed;
    case WrapperUnregistrationFailed;
    case WrapperRestorationFailed;

    /* Filter operations */
    case FilterNotFound;
    case FilterFailed;

    /* Cast/conversion operations */
    case CastFailed;
    case CastNotSupported;
    case MakeSeekableFailed;
    case BufferedDataLost;

    /* Network/socket operations */
    case NetworkSendFailed;
    case NetworkRecvFailed;
    case SslNotSupported;
    case ResumptionFailed;
    case SocketPathTooLong;
    case OobNotSupported;
    case ProtocolError;
    case InvalidUrl;
    case InvalidResponse;
    case InvalidHeader;
    case InvalidParam;
    case RedirectLimit;
    case AuthFailed;
    case TimeOut;

    /* Encoding/decoding/archiving operations */
    case ArchivingFailed;
    case EncodingFailed;
    case DecodingFailed;
    case InvalidFormat;

    /* Resource/allocation operations */
    case AllocationFailed;
    case TemporaryFileFailed;

    /* Locking operations */
    case LockFailed;
    case LockNotSupported;

    /* Userspace stream operations */
    case UserspaceNotImplemented;
    case UserspaceInvalidReturn;
    case UserspaceCallFailed;
}
```

```php
<?php
echo count(StreamErrorCode::cases()), " cases:\n";
echo wordwrap(implode(', ', array_map(fn (StreamErrorCode $c) => $c->name, StreamErrorCode::cases())), 96), "\n\n";

// Branch on the code instead of parsing the message.
function explain(string $url): string
{
    $context = stream_context_create(['stream' => ['error_mode' => StreamErrorMode::Silent]]);
    stream_clear_errors();
    fopen($url, 'r', false, $context);
    $error = stream_last_errors()[0] ?? null;

    return match ($error?->code) {
        null => 'opened',
        StreamErrorCode::OpenFailed => 'cannot open (' . $error->wrapperName . ')',
        default => $error->code->name,
    };
}

echo explain('/nonexistent/file.txt'), "\n";
echo explain('data:text/plain;base64,###'), "\n";
echo explain('data:text/plain,ok'), "\n";
```

```text
78 cases:
None, Generic, ReadFailed, WriteFailed, SeekFailed, SeekNotSupported, FlushFailed,
TruncateFailed, ConnectFailed, BindFailed, ListenFailed, AcceptFailed, NotWritable, NotReadable,
Disabled, NotFound, PermissionDenied, AlreadyExists, InvalidPath, PathTooLong, OpenFailed,
CreateFailed, DupFailed, UnlinkFailed, RenameFailed, MkdirFailed, RmdirFailed, StatFailed,
MetaFailed, ChmodFailed, ChownFailed, CopyFailed, TouchFailed, InvalidMode, InvalidMeta,
ModeNotSupported, Readonly, RecursionDetected, NotImplemented, NoOpener, PersistentNotSupported,
WrapperNotFound, WrapperDisabled, ProtocolUnsupported, WrapperRegistrationFailed,
WrapperUnregistrationFailed, WrapperRestorationFailed, FilterNotFound, FilterFailed, CastFailed,
CastNotSupported, MakeSeekableFailed, BufferedDataLost, NetworkSendFailed, NetworkRecvFailed,
SslNotSupported, ResumptionFailed, SocketPathTooLong, OobNotSupported, ProtocolError,
InvalidUrl, InvalidResponse, InvalidHeader, InvalidParam, RedirectLimit, AuthFailed, TimeOut,
ArchivingFailed, EncodingFailed, DecodingFailed, InvalidFormat, AllocationFailed,
TemporaryFileFailed, LockFailed, LockNotSupported, UserspaceNotImplemented,
UserspaceInvalidReturn, UserspaceCallFailed

cannot open (plainfile)
cannot open (RFC2397)
opened
```

Source: [UPGRADING L931-L932](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L931-L932), RFC: <https://wiki.php.net/rfc/stream_errors>

### `Io\Poll\Context`

`Io\Poll\Context` is the central object of the polling API: it owns a polling backend and the set of watched handles. The constructor takes an `Io\Poll\Backend` case; the default `Backend::Auto` selects the best backend available on the platform. `add()` registers a handle for a list of `Io\Poll\Event` cases, with optional user data, and returns an `Io\Poll\Watcher`. `wait()` blocks until at least one watcher triggers or the timeout expires and returns the triggered watchers; a `null` timeout waits without limit, and `$maxEvents` caps the number of watchers returned by one call. `getBackend()` returns the backend in use. The class is final and cannot be cloned or serialised.

Per the RFC, the constructor throws `BackendUnavailableException` or `FailedContextInitializationException`, `add()` throws `FailedHandleAddException`, `InvalidHandleException` or `HandleAlreadyWatchedException`, and `wait()` throws `FailedPollWaitException`. The RFC text declares `wait()` with separate seconds and microseconds parameters; the stub at the tag takes a `?Time\Duration`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

final class Context
{
    public function __construct(Backend $backend = Backend::Auto) {}
    public function add(Handle $handle, array $events, mixed $data = null): Watcher {}
    /** @return list<Watcher> */
    public function wait(?\Time\Duration $timeout = null, ?int $maxEvents = null): array {}
    public function getBackend(): Backend {}
}
```

```php
<?php
use Io\Poll\{Backend, Context, Event};
use Time\Duration;

$context = new Context();                 // same as new Context(Backend::Auto)
var_dump($context->getBackend() instanceof Backend, $context->getBackend() !== Backend::Auto);

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context->add(new StreamPollHandle($a), [Event::Write], 'socket a');
$context->add(new StreamPollHandle($b), [Event::Write], 'socket b');

// Both sockets are writable; wait() returns the watchers that triggered.
$ready = $context->wait(Duration::fromSeconds(1));
$data = array_map(fn (Io\Poll\Watcher $watcher) => $watcher->getData(), $ready);
sort($data);
var_dump($data);

// $maxEvents caps how many watchers one call returns.
var_dump(count($context->wait(Duration::fromSeconds(1), 1)));

// wait() validates its arguments.
foreach ([
    fn () => $context->wait(Duration::fromSeconds(1)->negate()),
    fn () => $context->wait(maxEvents: 0),
] as $call) {
    try {
        $call();
    } catch (ValueError $e) {
        echo $e->getMessage(), "\n";
    }
}
```

```text
bool(true)
bool(true)
array(2) {
  [0]=>
  string(8) "socket a"
  [1]=>
  string(8) "socket b"
}
int(1)
Io\Poll\Context::wait(): Argument #1 ($timeout) must not be negative
Io\Poll\Context::wait(): Argument #2 ($maxEvents) must be greater than 0
```

Source: [UPGRADING L933-L933](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L933-L933), [UPGRADING L433-L434](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L433-L434), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\Watcher`

`Io\Poll\Watcher` is the registration of one handle in a `Context`. It is returned by `Context::add()` and by `Context::wait()` and cannot be created with `new`. It gives access to the handle, the watched events, the events that triggered in the last `wait()` and the user data. `modify()`, `modifyEvents()` and `modifyData()` change the registration; `remove()` ends it. After removal the watcher is inactive and cannot be reused; calling a modifying method or `remove()` on it throws `InactiveWatcherException`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

final class Watcher
{
    private final function __construct() {}
    public function getHandle(): Handle {}
    /** @return list<Event> */
    public function getWatchedEvents(): array {}
    /** @return list<Event> */
    public function getTriggeredEvents(): array {}
    public function getData(): mixed {}
    public function hasTriggered(Event $event): bool {}
    public function isActive(): bool {}
    public function modify(array $events, mixed $data = null): void {}
    public function modifyEvents(array $events): void {}
    public function modifyData(mixed $data): void {}
    public function remove(): void {}
}
```

```php
<?php
use Io\Poll\{Context, Event, Watcher};
use Time\Duration;

[$reader, $writer] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context();
$handle = new StreamPollHandle($reader);

// Watchers are created by Context::add(), not with "new".
$watcher = $context->add($handle, [Event::Read], ['id' => 7]);
var_dump($watcher instanceof Watcher, $watcher->getHandle() === $handle, $watcher->isActive());
var_dump($watcher->getData());

fwrite($writer, 'x');
$context->wait(Duration::fromSeconds(1));
var_dump($watcher->hasTriggered(Event::Read), $watcher->hasTriggered(Event::Write));
var_dump($watcher->getTriggeredEvents());

$watcher->modify([Event::Read, Event::OneShot], 'replaced');   // events and data
$watcher->modifyEvents([Event::Write]);                         // events only
$watcher->modifyData(42);                                       // data only
var_dump($watcher->getWatchedEvents(), $watcher->getData());

$watcher->remove();
var_dump($watcher->isActive());

try {
    new Watcher();
} catch (Error $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
bool(true)
bool(true)
bool(true)
array(1) {
  ["id"]=>
  int(7)
}
bool(true)
bool(false)
array(1) {
  [0]=>
  enum(Io\Poll\Event::Read)
}
array(1) {
  [0]=>
  enum(Io\Poll\Event::Write)
}
int(42)
bool(false)
Error: Call to private Io\Poll\Watcher::__construct() from global scope
```

Source: [UPGRADING L934-L934](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L934-L934), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\Backend` enum

`Io\Poll\Backend` names the polling mechanisms: `Auto`, `Poll`, `Epoll`, `Kqueue`, `EventPorts` and `WSAPoll`. `Auto` lets PHP choose; the RFC states that users generally should not need to specify a backend. `Backend::getAvailableBackends()` lists the backends of the current platform, `isAvailable()` tests one case, and `supportsEdgeTriggering()` tells whether a backend supports `Event::EdgeTriggered`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

enum Backend
{
    case Auto;
    case Poll;
    case Epoll;
    case Kqueue;
    case EventPorts;
    case WSAPoll;

    /** @return list<Backend> */
    static public function getAvailableBackends(): array {}
    public function isAvailable(): bool {}
    public function supportsEdgeTriggering(): bool {}
}
```

The run below is on Linux, where the `Poll` and `Epoll` backends are available.

```php
<?php
use Io\Poll\Backend;
use Io\Poll\Context;
use Io\Poll\Event;

echo 'Backend cases: ', implode(', ', array_map(fn (Backend $b) => $b->name, Backend::cases())), "\n";
echo 'Event cases: ', implode(', ', array_map(fn (Event $e) => $e->name, Event::cases())), "\n";

foreach (Backend::getAvailableBackends() as $backend) {
    printf("%s: available=%s edge-triggered=%s\n",
        $backend->name,
        var_export($backend->isAvailable(), true),
        var_export($backend->supportsEdgeTriggering(), true));
}

var_dump(Backend::Kqueue->isAvailable());

// An explicit backend can be requested; Poll exists on every POSIX system.
var_dump(new Context(Backend::Poll)->getBackend());
```

```text
Backend cases: Auto, Poll, Epoll, Kqueue, EventPorts, WSAPoll
Event cases: Read, Write, Error, HangUp, ReadHangUp, OneShot, EdgeTriggered
Poll: available=true edge-triggered=false
Epoll: available=true edge-triggered=true
bool(false)
enum(Io\Poll\Backend::Poll)
```

Source: [UPGRADING L935-L935](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L935-L935), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\Event` enum

`Io\Poll\Event` names both the conditions to watch and the conditions reported. `Read`, `Write` and `ReadHangUp` can be requested and reported; the RFC limits `ReadHangUp` to Linux epoll. `Error` and `HangUp` are monitored automatically by every backend and only appear in the reported events. `OneShot` disarms event delivery after one trigger; the watcher remains active and can be rearmed with `modifyEvents()` or `modify()`, unlike a watcher removed with `remove()`. `EdgeTriggered` reports state changes instead of state and is supported by epoll and kqueue only. The events are passed as an array of cases; anything else throws `TypeError`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

enum Event {
    case Read;
    case Write;
    case Error;
    case HangUp;
    case ReadHangUp;
    case OneShot;
    case EdgeTriggered;
}
```

```php
<?php
use Io\Poll\{Context, Event};
use Time\Duration;

function names(array $events): string
{
    return implode(', ', array_map(fn (Event $e) => $e->name, $events));
}

echo names(Event::cases()), "\n";

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context();
$watcher = $context->add(new StreamPollHandle($a), [Event::Read, Event::Write]);

// Writable, nothing to read yet.
$context->wait(Duration::fromSeconds(1));
echo names($watcher->getTriggeredEvents()), "\n";

// The peer writes and closes. HangUp is reported although it was not requested.
fwrite($b, 'bye');
fclose($b);
$context->wait(Duration::fromSeconds(1));
echo names($watcher->getTriggeredEvents()), "\n";

// Only Event cases are accepted in the events array.
try {
    $context->add(new StreamPollHandle(STDIN), ['read']);
} catch (TypeError $e) {
    echo $e->getMessage(), "\n";
}
```

```text
Read, Write, Error, HangUp, ReadHangUp, OneShot, EdgeTriggered
Write
Read, Write, HangUp
Io\Poll\Context::add(): Argument #2 ($events) must be array of Event enums
```

The RFC says that `OneShot` automatically removes the watcher. In PHP 8.6.0 it is disarmed instead, and changing its events rearms it ([ext/standard/io_poll.c L476-L490](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/io_poll.c#L476-L490)):

```php
<?php
use Io\Poll\{Context, Event};
use Time\Duration;

[$reader, $writer] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context();
$watcher = $context->add(new StreamPollHandle($reader), [Event::Write, Event::OneShot]);
$timeout = Duration::fromSeconds(0);

var_dump(count($context->wait($timeout)));
var_dump($watcher->isActive());
var_dump(count($context->wait($timeout)));
$watcher->modifyEvents([Event::Write, Event::OneShot]);
var_dump(count($context->wait($timeout)));

$watcher->remove();
fclose($reader);
fclose($writer);
```

```text
int(1)
bool(true)
int(0)
int(1)
```

Source: [UPGRADING L936-L936](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L936-L936), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\Handle` interface

`Io\Poll\Handle` is a marker interface for objects that can be polled. It declares no methods and serves purely as a type for `Context::add()` and `Watcher::getHandle()`. Only internal classes can implement it; a user class that tries stops with a fatal error. The handle implementation that PHP 8.6.0 provides is `StreamPollHandle`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

interface Handle
{
}
```

```php
<?php
var_dump(interface_exists(Io\Poll\Handle::class));
var_dump(new StreamPollHandle(fopen('php://memory', 'r')) instanceof Io\Poll\Handle);

class MyHandle implements Io\Poll\Handle
{
}
```

```text
bool(true)
bool(true)

Fatal error: Io\Poll\Handle cannot be implemented by user classes in Standard input code on line 5
Stack trace:
#0 {main}
```

Source: [UPGRADING L937-L937](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L937-L937), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\IoException`

`Io\IoException` extends `Exception` and is the root of the exception hierarchy of the `Io` namespace. Every exception of the polling API extends it through `Io\Poll\PollException`, so one `catch (Io\IoException $e)` covers them all.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io;

class IoException extends \Exception {}
```

```php
<?php
var_dump(get_parent_class(Io\IoException::class));

// Io\IoException is the root: every polling exception can be caught as one.
try {
    new Io\Poll\Context(Io\Poll\Backend::WSAPoll);
} catch (Io\IoException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(9) "Exception"
Io\Poll\BackendUnavailableException: Backend WSAPoll not available
```

Source: [UPGRADING L938-L938](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L938-L938), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\PollException`

`Io\Poll\PollException` extends `Io\IoException` and is the common parent of the polling exceptions: `FailedPollOperationException` with its four subclasses, `BackendUnavailableException`, `InactiveWatcherException`, `HandleAlreadyWatchedException` and `InvalidHandleException`.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class PollException extends \Io\IoException {}
```

```php
<?php
use Io\Poll\{Context, Event, PollException};

var_dump(get_parent_class(PollException::class));

$context = new Context();
[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context->add(new StreamPollHandle($a), [Event::Read]);

// PollException is the common parent of the exceptions of the polling API.
try {
    $context->add(new StreamPollHandle($a), [Event::Read]);
} catch (PollException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(14) "Io\IoException"
Io\Poll\HandleAlreadyWatchedException: Handle already added
```

Source: [UPGRADING L939-L939](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L939-L939), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\FailedPollOperationException`

`Io\Poll\FailedPollOperationException` is the abstract parent of the exceptions thrown when an operation of the polling backend fails. Its `ERROR_*` constants classify the failure, and `getCode()` of a concrete subclass returns one of them. The concrete subclasses are `FailedContextInitializationException`, `FailedHandleAddException`, `FailedWatcherModificationException` and `FailedPollWaitException`.

Declaration (`ext/standard/io_poll.stub.php`; the example prints the values):

```php
namespace Io\Poll;

abstract class FailedPollOperationException extends PollException
{
    public const int ERROR_NONE = UNKNOWN;
    public const int ERROR_SYSTEM = UNKNOWN;
    public const int ERROR_NOMEM = UNKNOWN;
    public const int ERROR_INVALID = UNKNOWN;
    public const int ERROR_EXISTS = UNKNOWN;
    public const int ERROR_NOTFOUND = UNKNOWN;
    public const int ERROR_TIMEOUT = UNKNOWN;
    public const int ERROR_INTERRUPTED = UNKNOWN;
    public const int ERROR_PERMISSION = UNKNOWN;
    public const int ERROR_TOOBIG = UNKNOWN;
    public const int ERROR_AGAIN = UNKNOWN;
    public const int ERROR_NOSUPPORT = UNKNOWN;
}
```

```php
<?php
use Io\Poll\{Backend, Context, Event, FailedPollOperationException};

$class = new ReflectionClass(FailedPollOperationException::class);
var_dump($class->isAbstract(), $class->getParentClass()->name);

foreach ($class->getConstants() as $name => $value) {
    echo $name, ' = ', $value, "\n";
}

// getCode() of a concrete subclass is one of these constants.
[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
try {
    // The poll backend has no edge-triggered mode.
    new Context(Backend::Poll)->add(new StreamPollHandle($a), [Event::Read, Event::EdgeTriggered]);
} catch (FailedPollOperationException $e) {
    var_dump($e::class, $e->getCode() === FailedPollOperationException::ERROR_NOSUPPORT);
}
```

```text
bool(true)
string(21) "Io\Poll\PollException"
ERROR_NONE = 0
ERROR_SYSTEM = 1
ERROR_NOMEM = 2
ERROR_INVALID = 3
ERROR_EXISTS = 4
ERROR_NOTFOUND = 5
ERROR_TIMEOUT = 6
ERROR_INTERRUPTED = 7
ERROR_PERMISSION = 8
ERROR_TOOBIG = 9
ERROR_AGAIN = 10
ERROR_NOSUPPORT = 11
string(32) "Io\Poll\FailedHandleAddException"
bool(true)
```

Source: [UPGRADING L940-L940](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L940-L940), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\FailedContextInitializationException`

`Io\Poll\FailedContextInitializationException` extends `FailedPollOperationException`. The RFC documents it as thrown by the `Context` constructor when the backend cannot be initialised.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class FailedContextInitializationException extends FailedPollOperationException {}
```

No failing initialisation could be provoked in a normal process, so the example shows the class hierarchy and an instance thrown by hand.

```php
<?php
use Io\Poll\FailedContextInitializationException;
use Io\Poll\FailedPollOperationException;

$class = new ReflectionClass(FailedContextInitializationException::class);
var_dump($class->getParentClass()->name, $class->isInstantiable());

// The failure itself is not provoked here; the exception is raised by hand
// to show that it carries a FailedPollOperationException::ERROR_* code.
try {
    throw new FailedContextInitializationException('simulated failure', FailedContextInitializationException::ERROR_NOMEM);
} catch (FailedPollOperationException $e) {
    echo $e::class, ': ', $e->getMessage(), ' (code ', $e->getCode(), ")\n";
}
```

```text
string(36) "Io\Poll\FailedPollOperationException"
bool(true)
Io\Poll\FailedContextInitializationException: simulated failure (code 2)
```

Source: [UPGRADING L941-L941](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L941-L941), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\FailedHandleAddException`

`Io\Poll\FailedHandleAddException` extends `FailedPollOperationException` and is thrown by `Context::add()` when the backend refuses the handle. In the example the `Poll` backend rejects `Event::EdgeTriggered` with the code `ERROR_NOSUPPORT`. The php-src test `ext/standard/tests/poll/poll_stream_add_unpollable.phpt` shows the same exception when epoll is given a regular file, which does not support polling.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class FailedHandleAddException extends FailedPollOperationException {}
```

```php
<?php
use Io\Poll\{Backend, Context, Event, FailedHandleAddException};

var_dump(get_parent_class(FailedHandleAddException::class));

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);

// The poll backend does not support edge-triggered watching.
try {
    new Context(Backend::Poll)->add(new StreamPollHandle($a), [Event::Read, Event::EdgeTriggered]);
} catch (FailedHandleAddException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
    var_dump($e->getCode() === FailedHandleAddException::ERROR_NOSUPPORT);
}
```

```text
string(36) "Io\Poll\FailedPollOperationException"
Io\Poll\FailedHandleAddException: Failed to add handle
bool(true)
```

Source: [UPGRADING L942-L942](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L942-L942), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\FailedWatcherModificationException`

`Io\Poll\FailedWatcherModificationException` extends `FailedPollOperationException` and is thrown by `Watcher::modify()` and `Watcher::modifyEvents()` when the backend refuses the change. In the example the `Poll` backend rejects a change to `Event::EdgeTriggered`; the watcher stays active with its previous registration.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class FailedWatcherModificationException extends FailedPollOperationException {}
```

```php
<?php
use Io\Poll\{Backend, Context, Event, FailedWatcherModificationException};

var_dump(get_parent_class(FailedWatcherModificationException::class));

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context(Backend::Poll);
$watcher = $context->add(new StreamPollHandle($a), [Event::Read]);

// The poll backend does not support edge-triggered watching.
try {
    $watcher->modifyEvents([Event::Read, Event::EdgeTriggered]);
} catch (FailedWatcherModificationException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
    var_dump($e->getCode() === FailedWatcherModificationException::ERROR_NOSUPPORT);
}

// The watcher itself stays active.
var_dump($watcher->isActive());
```

```text
string(36) "Io\Poll\FailedPollOperationException"
Io\Poll\FailedWatcherModificationException: Failed to modify watcher in polling system
bool(true)
bool(true)
```

Source: [UPGRADING L943-L943](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L943-L943), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\FailedPollWaitException`

`Io\Poll\FailedPollWaitException` extends `FailedPollOperationException`. The RFC documents it as thrown by `Context::wait()` when the wait operation of the backend fails.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class FailedPollWaitException extends FailedPollOperationException {}
```

No failing wait could be provoked in a normal process, so the example shows the class hierarchy and an instance thrown by hand.

```php
<?php
use Io\Poll\FailedPollWaitException;
use Io\Poll\FailedPollOperationException;

$class = new ReflectionClass(FailedPollWaitException::class);
var_dump($class->getParentClass()->name, $class->isInstantiable());

// The failure itself is not provoked here; the exception is raised by hand
// to show that it carries a FailedPollOperationException::ERROR_* code.
try {
    throw new FailedPollWaitException('simulated failure', FailedPollWaitException::ERROR_INTERRUPTED);
} catch (FailedPollOperationException $e) {
    echo $e::class, ': ', $e->getMessage(), ' (code ', $e->getCode(), ")\n";
}
```

```text
string(36) "Io\Poll\FailedPollOperationException"
bool(true)
Io\Poll\FailedPollWaitException: simulated failure (code 7)
```

Source: [UPGRADING L944-L944](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L944-L944), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\BackendUnavailableException`

`Io\Poll\BackendUnavailableException` extends `PollException` and is thrown by the `Context` constructor when the requested backend does not exist on the platform. `Backend::isAvailable()` tests this without an exception.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class BackendUnavailableException extends PollException {}
```

```php
<?php
use Io\Poll\{Backend, BackendUnavailableException, Context};

var_dump(get_parent_class(BackendUnavailableException::class));

// WSAPoll exists only on Windows; this example ran on Linux.
var_dump(Backend::WSAPoll->isAvailable());
try {
    new Context(Backend::WSAPoll);
} catch (BackendUnavailableException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(21) "Io\Poll\PollException"
bool(false)
Io\Poll\BackendUnavailableException: Backend WSAPoll not available
```

Source: [UPGRADING L945-L945](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L945-L945), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\InactiveWatcherException`

`Io\Poll\InactiveWatcherException` extends `PollException` and is thrown when `modify()`, `modifyEvents()`, `modifyData()` or `remove()` is called on a watcher that is no longer active. A watcher becomes inactive through `remove()`; in the run below a watcher was also inactive after its `Context` had been destroyed.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class InactiveWatcherException extends PollException {}
```

```php
<?php
use Io\Poll\{Context, Event, InactiveWatcherException};

var_dump(get_parent_class(InactiveWatcherException::class));

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context();
$watcher = $context->add(new StreamPollHandle($a), [Event::Read]);
$watcher->remove();
var_dump($watcher->isActive());

foreach ([
    'modify' => fn () => $watcher->modify([Event::Write]),
    'modifyEvents' => fn () => $watcher->modifyEvents([Event::Write]),
    'modifyData' => fn () => $watcher->modifyData('x'),
    'remove' => fn () => $watcher->remove(),
] as $method => $call) {
    try {
        $call();
        echo $method, ": no exception\n";
    } catch (InactiveWatcherException $e) {
        echo $method, ': ', $e->getMessage(), "\n";
    }
}

// A watcher also becomes inactive when its Context is destroyed.
$other = new Context();
$orphan = $other->add(new StreamPollHandle($b), [Event::Read]);
unset($other);
var_dump($orphan->isActive());
```

```text
string(21) "Io\Poll\PollException"
bool(false)
modify: Cannot modify inactive watcher
modifyEvents: Cannot modify inactive watcher
modifyData: Cannot modify inactive watcher
remove: Cannot remove inactive watcher
bool(false)
```

Source: [UPGRADING L946-L946](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L946-L946), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\HandleAlreadyWatchedException`

`Io\Poll\HandleAlreadyWatchedException` extends `PollException` and is thrown by `Context::add()` when the handle is already watched by that context. In the run below a second `StreamPollHandle` for the same stream counted as the same handle, while a different `Context` could watch the stream.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class HandleAlreadyWatchedException extends PollException {}
```

```php
<?php
use Io\Poll\{Context, Event, HandleAlreadyWatchedException};

var_dump(get_parent_class(HandleAlreadyWatchedException::class));

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$context = new Context();
$context->add(new StreamPollHandle($a), [Event::Read]);

// A second handle for the same stream counts as the same handle.
try {
    $context->add(new StreamPollHandle($a), [Event::Write]);
} catch (HandleAlreadyWatchedException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}

// Another context may watch the same stream.
$second = new Context();
var_dump($second->add(new StreamPollHandle($a), [Event::Write])->isActive());
```

```text
string(21) "Io\Poll\PollException"
Io\Poll\HandleAlreadyWatchedException: Handle already added
bool(true)
```

Source: [UPGRADING L947-L947](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L947-L947), RFC: <https://wiki.php.net/rfc/poll_api>

### `Io\Poll\InvalidHandleException`

`Io\Poll\InvalidHandleException` extends `PollException` and is thrown when a handle cannot be used for polling, for example because its stream has been closed. The RFC lists it for `Context::add()` and for the modifying methods of `Watcher`. The RFC also lists it for the `StreamPollHandle` constructor; in PHP 8.6.0 the constructor throws `TypeError` for a closed stream instead.

Declaration (`ext/standard/io_poll.stub.php`):

```php
namespace Io\Poll;

class InvalidHandleException extends PollException {}
```

```php
<?php
use Io\Poll\{Context, Event, InvalidHandleException};

var_dump(get_parent_class(InvalidHandleException::class));

[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
$handle = new StreamPollHandle($a);
fclose($a);

// The stream behind the handle has been closed.
try {
    new Context()->add($handle, [Event::Read]);
} catch (InvalidHandleException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
string(21) "Io\Poll\PollException"
Io\Poll\InvalidHandleException: Invalid handle for polling
```

Source: [UPGRADING L948-L948](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L948-L948), RFC: <https://wiki.php.net/rfc/poll_api>

### `StreamPollHandle`

`StreamPollHandle` is the `Io\Poll\Handle` implementation for PHP streams and lives in the global namespace. The constructor takes a stream resource, `getStream()` returns it, and `isValid()` returns `false` when the stream has been closed or is at EOF. The class is final and cannot be serialised.

Declaration (`ext/standard/io_poll.stub.php`):

```php
final class StreamPollHandle implements Io\Poll\Handle
{
    /** @param resource $stream */
    public function __construct($stream) {}
    /** @return resource */
    public function getStream() {}
    public function isValid(): bool {}
}
```

```php
<?php
[$a, $b] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);

$handle = new StreamPollHandle($a);
var_dump($handle instanceof Io\Poll\Handle);
var_dump($handle->getStream() === $a);
var_dump($handle->isValid());

// The handle is also invalid while the stream is open but at EOF.
fclose($b);
fread($a, 1);
var_dump(is_resource($a), $handle->isValid());

// The handle becomes invalid when the stream is closed.
fclose($a);
var_dump($handle->isValid());

try {
    new StreamPollHandle('not a stream');
} catch (TypeError $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

```text
bool(true)
bool(true)
bool(true)
bool(true)
bool(false)
bool(false)
TypeError: StreamPollHandle::__construct(): Argument #1 ($stream) must be of type resource, string given
```

Source: [UPGRADING L949-L950](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L949-L950), RFC: <https://wiki.php.net/rfc/poll_api>

## URI

### `Uri\Rfc3986\UriBuilder`

`Uri\Rfc3986\UriBuilder` builds a `Uri\Rfc3986\Uri` from its components. Every setter returns the builder, so calls can be chained; a setter validates its component and throws `Uri\InvalidUriException` for malformed input. `build()` checks the rules that involve several components, optionally resolves the result against a base URI and returns the `Uri` object. `reset()` clears all components. The class synopsis in the RFC omits `setPort()`, which the RFC's examples use and the stub at the tag declares.

Declaration (`ext/uri/php_uri.stub.php`):

```php
namespace Uri\Rfc3986;

final class UriBuilder
{
    private ?string $scheme = null;
    private ?string $userinfo = null;
    private ?string $host = null;
    private ?int $port = null;
    private string $path = "";
    private ?string $query = null;
    private ?string $fragment = null;

    public function reset(): static {}
    public function setScheme(?string $scheme): static {}
    public function setUserInfo(#[\SensitiveParameter] ?string $userInfo): static {}
    public function setHost(?string $host): static {}
    public function setPort(?int $port): static {}
    public function setPath(string $path): static {}
    public function setQuery(?string $query): static {}
    public function setFragment(?string $fragment): static {}
    public function build(?\Uri\Rfc3986\Uri $baseUrl = null): \Uri\Rfc3986\Uri {}
}
```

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

Source: [UPGRADING L953-L954](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L953-L954), RFC: <https://wiki.php.net/rfc/uri_followup#uri_building>

### `Uri\WhatWg\UrlBuilder`

`Uri\WhatWg\UrlBuilder` builds a `Uri\WhatWg\Url` from its components. It differs from the RFC 3986 builder in three ways: the scheme is a required string, user name and password have separate setters, and `build()` takes a second, by-reference argument that receives the soft validation errors as `Uri\WhatWg\UrlValidationError` objects. Malformed input throws `Uri\WhatWg\InvalidUrlException`.

The RFC text declares `setScheme(?string $scheme)` and names the by-reference argument `$errors`; the stub at the tag is shown below. The class synopsis in the RFC omits `setPort()`, which the RFC's examples use and the stub at the tag declares.

Declaration (`ext/uri/php_uri.stub.php`):

```php
namespace Uri\WhatWg;

final class UrlBuilder
{
    private string $scheme = "";
    private ?string $username = null;
    private ?string $password = null;
    private ?string $host = null;
    private ?int $port = null;
    private string $path = "";
    private ?string $query = null;
    private ?string $fragment = null;

    public function reset(): static {}
    public function setScheme(string $scheme): static {}
    public function setUsername(?string $username): static {}
    public function setPassword(#[\SensitiveParameter] ?string $password): static {}
    public function setHost(?string $host): static {}
    public function setPort(?int $port): static {}
    public function setPath(string $path): static {}
    public function setQuery(?string $query): static {}
    public function setFragment(?string $fragment): static {}
    /** @param array $softErrors */
    public function build(?\Uri\WhatWg\Url $baseUrl = null, &$softErrors = null): \Uri\WhatWg\Url {}
}
```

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

Source: [UPGRADING L953-L954](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L953-L954), RFC: <https://wiki.php.net/rfc/uri_followup#uri_building>

### `Uri\WhatWg\UrlPercentEncodingMode` enum

`Uri\WhatWg\UrlPercentEncodingMode` selects the percent-encode set that `Uri\WhatWg\url_percent_encode()` applies. Each case corresponds to a URL component or context: `Username`, `Password`, `OpaqueHost`, `Path`, `OpaquePath`, `PathSegment`, `Query`, `SpecialQuery`, `FormQuery` and `Fragment`.

The RFC also proposes `Uri\Rfc3986\UriPercentEncodingMode` and `Uri\Rfc3986\uri_percent_encode()`. Neither is in the stub at the tag or in `UPGRADING`, and neither exists in PHP 8.6.0.

Declaration (`ext/uri/php_uri.stub.php`):

```php
namespace Uri\WhatWg;

enum UrlPercentEncodingMode
{
    case Username;
    case Password;
    case OpaqueHost;
    case Path;
    case OpaquePath;
    case PathSegment;
    case Query;
    case SpecialQuery;
    case FormQuery;
    case Fragment;
}

function url_percent_encode(string $input, \Uri\WhatWg\UrlPercentEncodingMode $mode): string {}
```

```php
<?php
use Uri\WhatWg\UrlPercentEncodingMode;
use function Uri\WhatWg\url_percent_encode;

// Each case selects the percent-encode set of one URL component.
foreach (UrlPercentEncodingMode::cases() as $mode) {
    printf("%-12s %s\n", $mode->name, url_percent_encode('a b/c?d#e', $mode));
}
```

```text
Username     a%20b%2Fc%3Fd%23e
Password     a%20b%2Fc%3Fd%23e
OpaqueHost   a b/c?d#e
Path         a%20b/c%3Fd%23e
OpaquePath   a b/c?d#e
PathSegment  a%20b%2Fc%3Fd%23e
Query        a%20b/c?d%23e
SpecialQuery a%20b/c?d%23e
FormQuery    a+b%2Fc%3Fd%23e
Fragment     a%20b/c?d#e
```

Source: [UPGRADING L955-L956](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L955-L956), RFC: <https://wiki.php.net/rfc/uri_followup#percent-encoding_support>

### `Uri\Rfc3986\UriType`, `Uri\Rfc3986\UriHostType` and `Uri\WhatWg\UrlHostType` enums

Three more enums are new in the URI extension. Section 7 of `UPGRADING` does not list them; they are the return types of the methods listed in section 6. `Uri\Rfc3986\UriType` is returned by `Uri\Rfc3986\Uri::getUriType()`, `Uri\Rfc3986\UriHostType` by `Uri\Rfc3986\Uri::getHostType()` and `Uri\WhatWg\UrlHostType` by `Uri\WhatWg\Url::getHostType()`.

Declarations (`ext/uri/php_uri.stub.php`):

```php
namespace Uri\Rfc3986 {
    enum UriType
    {
        case AbsolutePathReference;
        case RelativePathReference;
        case NetworkPathReference;
        case Uri;
    }

    enum UriHostType
    {
        case IpV4;
        case IpV6;
        case IpVFuture;
        case RegisteredName;
    }
}

namespace Uri\WhatWg {
    enum UrlHostType
    {
        case IpV4;
        case IpV6;
        case Domain;
        case Opaque;
        case Empty;
    }
}
```

```php
<?php
foreach ([Uri\Rfc3986\UriType::class, Uri\Rfc3986\UriHostType::class, Uri\WhatWg\UrlHostType::class] as $enum) {
    echo $enum, ': ', implode(', ', array_map(fn (UnitEnum $case) => $case->name, $enum::cases())), "\n";
}

var_dump(new Uri\Rfc3986\Uri('//example.com/path')->getUriType());
var_dump(new Uri\Rfc3986\Uri('https://[::1]/')->getHostType());
var_dump(new Uri\WhatWg\Url('https://example.com/')->getHostType());
```

```text
Uri\Rfc3986\UriType: AbsolutePathReference, RelativePathReference, NetworkPathReference, Uri
Uri\Rfc3986\UriHostType: IpV4, IpV6, IpVFuture, RegisteredName
Uri\WhatWg\UrlHostType: IpV4, IpV6, Domain, Opaque, Empty
enum(Uri\Rfc3986\UriType::NetworkPathReference)
enum(Uri\Rfc3986\UriHostType::IpV6)
enum(Uri\WhatWg\UrlHostType::Domain)
```

Source: [UPGRADING L884-L887](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L884-L887), RFC: <https://wiki.php.net/rfc/uri_followup#uri_type_detection>, <https://wiki.php.net/rfc/uri_followup#host_type_detection>
