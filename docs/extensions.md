# PHP 8.6.0 changes by extension

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This page is the per-extension view of the PHP 8.6.0 `UPGRADING` file. `UPGRADING` groups its entries under component labels such as `- Curl:` or `- Standard:`. Every label other than `Core` has one section below, so everything that changed in one extension can be read in one place. Language-level changes listed under `Core` are not repeated here: they are documented in `new-features.md`, `backward-incompatible-changes.md` and `deprecations.md`, and the `Core` INI, Windows, performance and miscellaneous entries are in `other-changes.md`.

How each section is organised:

- "Changed functions", "New constants" and the "Other changes" items taken from the UPGRADING section "Other Changes to Extensions" are documented here in full.
- "Backward incompatible changes", "New features", "Deprecated", "New functions" and "New classes and interfaces" are short summaries. The full write-ups are in `backward-incompatible-changes.md`, `new-features.md`, `deprecations.md`, `new-functions.md` and `new-classes.md`.
- SAPI, INI, Windows and performance entries appear as summaries under "Other changes". The full write-ups are in `other-changes.md`.
- Every `Source:` link points at the exact lines of `UPGRADING` in the `php-8.6.0` tag.
- Each example was run on PHP 8.6.0 (CLI, Linux x86-64) and the output block is copied from that run. Examples that call functions of an optional extension say which extension they need.

## BZ2

### BZ2: Deprecated

- **Objects as parameters of the bzip2 stream filters.** Passing an object as the parameter of the `bzip2.compress` and `bzip2.decompress` stream filters is deprecated. Call `get_object_vars()` on the object and pass the resulting array instead. Source: [UPGRADING L588-L590](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L588-L590), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_as_parameters_to_the_bzip2decompress_and_bzip2compress_stream_filters)

Details: `deprecations.md`.

## CLI

### CLI: Other changes

- **Built-in development server accepts the HTTP `QUERY` method.** Requests that use the `QUERY` method are now handled instead of being answered with `501 Not Implemented`. Source: [UPGRADING L548-L549](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L548-L549)
- **Built-in development server no longer reflects the `Host` header.** The server no longer reflects the `Host` header from requests. Source: [UPGRADING L550-L551](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L550-L551)

Details and an executed example: `other-changes.md`.

## COM

### COM: Backward incompatible changes

- **Cloning variant objects.** It is no longer possible to clone variant objects, because the cloning behaviour was ill-defined. Source: [UPGRADING L31-L32](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L31-L32)

Details: `backward-incompatible-changes.md`.

## Curl

### Curl: Backward incompatible changes

- **`CURLOPT_READFUNCTION` callback return value.** The callback registered with `CURLOPT_READFUNCTION` now throws a `ValueError` when it returns an integer other than `0`, `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE`. Source: [UPGRADING L35-L37](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L35-L37)

Details: `backward-incompatible-changes.md`.

### Curl: New features

- **`size_delivered` key in `curl_getinfo()`.** The array returned by `curl_getinfo()` has a new `size_delivered` key holding the total number of bytes passed to the download write callback. The same value is returned when `CURLINFO_SIZE_DELIVERED` is passed as the `$option` argument. Requires libcurl 8.20.0 or later. Source: [UPGRADING L375-L379](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L375-L379)
- **`CURLOPT_SEEKFUNCTION`.** Registers a callback that repositions a streamed request body, so libcurl can rewind and resend it on a redirect, multi-pass authentication, or a retried reused connection instead of failing with `CURLE_SEND_FAIL_REWIND`. The callback receives the `CurlHandle`, the offset and the origin, and must return one of `CURL_SEEKFUNC_OK`, `CURL_SEEKFUNC_FAIL` or `CURL_SEEKFUNC_CANTSEEK`. Source: [UPGRADING L380-L385](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L380-L385)

Details: `new-features.md`.

### Curl: New constants

PHP 8.6.0 adds six global constants to the curl extension:

- `CURLINFO_SIZE_DELIVERED` (libcurl >= 8.20.0)
- `CURLOPT_SEEKFUNCTION`
- `CURL_SEEKFUNC_OK`
- `CURL_SEEKFUNC_FAIL`
- `CURL_SEEKFUNC_CANTSEEK`
- `CURL_READFUNC_ABORT`

`CURLINFO_SIZE_DELIVERED` is registered only when PHP is compiled against libcurl 8.20.0 or later ([ext/curl/curl.stub.php L3145-L3151](https://github.com/php/php-src/blob/php-8.6.0/ext/curl/curl.stub.php#L3145-L3151)). `CURLOPT_SEEKFUNCTION` and the three `CURL_SEEKFUNC_*` return values belong to the seek callback described under "Curl: New features". `CURL_READFUNC_ABORT` is one of the integers a `CURLOPT_READFUNCTION` callback may return (see "Curl: Backward incompatible changes").

The script below prints the constants on a PHP 8.6.0 build linked against libcurl 8.14.1, which is older than 8.20.0, so `CURLINFO_SIZE_DELIVERED` is not defined there:

```php
<?php
foreach ([
    'CURLINFO_SIZE_DELIVERED',
    'CURLOPT_SEEKFUNCTION',
    'CURL_SEEKFUNC_OK',
    'CURL_SEEKFUNC_FAIL',
    'CURL_SEEKFUNC_CANTSEEK',
    'CURL_READFUNC_ABORT',
] as $name) {
    echo $name, ' = ', defined($name) ? var_export(constant($name), true) : '(not defined)', "\n";
}
```

```text
CURLINFO_SIZE_DELIVERED = (not defined)
CURLOPT_SEEKFUNCTION = 20167
CURL_SEEKFUNC_OK = 0
CURL_SEEKFUNC_FAIL = 1
CURL_SEEKFUNC_CANTSEEK = 2
CURL_READFUNC_ABORT = 268435456
```

Source: [UPGRADING L985-L990](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L985-L990)

## Date

### Date: New features

- **`Time\Duration` class.** A new `Time\Duration` class has been added. Source: [UPGRADING L388-L389](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L388-L389), [RFC: Duration class](https://wiki.php.net/rfc/duration_class)

Details: `new-features.md`.

### Date: Changed functions

#### Tentative static return types on DateTime, DateTimeImmutable, DateTimeZone, DateInterval and DatePeriod methods

The following methods now have a tentative `static` return type:

- `DateTime::createFromInterface()`
- `DateTimeImmutable::__set_state()`
- `DateTimeImmutable::modify()`
- `DateTimeImmutable::add()`
- `DateTimeImmutable::sub()`
- `DateTimeImmutable::setTimezone()`
- `DateTimeImmutable::setTime()`
- `DateTimeImmutable::setDate()`
- `DateTimeImmutable::setISODate()`
- `DateTimeImmutable::setTimestamp()`
- `DateTimeImmutable::createFromInterface()`
- `DateTimeZone::__set_state()`
- `DateInterval::__set_state()`
- `DatePeriod::__set_state()`

The stub file at the tag declares each of them with `@tentative-return-type` and `: static` ([ext/date/php_date.stub.php](https://github.com/php/php-src/blob/php-8.6.0/ext/date/php_date.stub.php)). `ReflectionMethod::getTentativeReturnType()` reports the type:

```php
<?php
$methods = [
    'DateTime::createFromInterface',
    'DateTimeImmutable::__set_state',
    'DateTimeImmutable::modify',
    'DateTimeImmutable::add',
    'DateTimeImmutable::sub',
    'DateTimeImmutable::setTimezone',
    'DateTimeImmutable::setTime',
    'DateTimeImmutable::setDate',
    'DateTimeImmutable::setISODate',
    'DateTimeImmutable::setTimestamp',
    'DateTimeImmutable::createFromInterface',
    'DateTimeZone::__set_state',
    'DateInterval::__set_state',
    'DatePeriod::__set_state',
];

foreach ($methods as $name) {
    $method = ReflectionMethod::createFromMethodName($name);
    printf("%-40s %s\n", $name . '()', $method->getTentativeReturnType());
}
```

```text
DateTime::createFromInterface()          static
DateTimeImmutable::__set_state()         static
DateTimeImmutable::modify()              static
DateTimeImmutable::add()                 static
DateTimeImmutable::sub()                 static
DateTimeImmutable::setTimezone()         static
DateTimeImmutable::setTime()             static
DateTimeImmutable::setDate()             static
DateTimeImmutable::setISODate()          static
DateTimeImmutable::setTimestamp()        static
DateTimeImmutable::createFromInterface() static
DateTimeZone::__set_state()              static
DateInterval::__set_state()              static
DatePeriod::__set_state()                static
```

On PHP 8.6.0 a subclass that overrides one of these methods with a declared return type that is not compatible with `static` gets a deprecation notice when the class is compiled. In the script below `Deadline::modify()` declares `DateTimeImmutable` and triggers the notice, while `Meeting::modify()` declares `static` and does not:

```php
<?php
class Deadline extends DateTimeImmutable
{
    public function modify(string $modifier): DateTimeImmutable
    {
        return parent::modify($modifier);
    }
}

class Meeting extends DateTimeImmutable
{
    public function modify(string $modifier): static
    {
        return parent::modify($modifier);
    }
}

$meeting = new Meeting('2026-11-19 10:00:00 UTC');
echo get_class($meeting->modify('+1 day')), "\n";
echo get_class($meeting->setTime(12, 30)), "\n";
```

```text

Deprecated: Return type of Deadline::modify(string $modifier): DateTimeImmutable should either be compatible with DateTimeImmutable::modify(string $modifier): static, or the #[\ReturnTypeWillChange] attribute should be used to temporarily suppress the notice in Standard input code on line 4
Meeting
Meeting
```

Source: [UPGRADING L705-L719](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L705-L719)

### Date: New classes and interfaces

- **`Time\Duration`.** New class. Source: [UPGRADING L898-L899](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L898-L899), [RFC: Duration class](https://wiki.php.net/rfc/duration_class)
- **`Time\TimeException`.** New class. Source: [UPGRADING L900-L901](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L900-L901), [RFC: Duration class](https://wiki.php.net/rfc/duration_class)

Details: `new-classes.md`.

## DOM

### DOM: Backward incompatible changes

- **Properties formerly documented as `@readonly` use asymmetric visibility.** Properties such as `DOMNode::$nodeType`, `DOMDocument::$xmlEncoding`, `DOMEntity::$actualEncoding`, `DOMEntity::$encoding` and `DOMEntity::$version` are now declared `public private(set)`. Writing to them from outside the class raises `Cannot modify private(set) property <class>::$<prop> from global scope` instead of the previous readonly modification error, and `ReflectionProperty::isWritable()` reports these properties accurately. Source: [UPGRADING L40-L47](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L40-L47)
- **Negative index on `Dom\DtdNamedNodeMap`.** Array access with a negative integer index now returns `null` instead of the first node. Source: [UPGRADING L48-L49](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L48-L49)
- **Index above `INT_MAX` on `Dom\DtdNamedNodeMap`.** Array access now raises a `ValueError` when the integer index is greater than `INT_MAX`, instead of overflowing to a smaller index. Source: [UPGRADING L50-L52](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L50-L52)

Details: `backward-incompatible-changes.md`.

### DOM: Other changes

- **`splitText()` performance.** `splitText()` is faster and consumes less memory. Source: [UPGRADING L1144](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1144-L1144)

Details: `other-changes.md`.

## Fileinfo

### Fileinfo: New features

- **`finfo_file()` and remote streams.** `finfo_file()` now works with remote streams. Source: [UPGRADING L392](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L392-L392)

Details: `new-features.md`.

### Fileinfo: Other changes

#### Fileinfo upgraded to file 5.48

The bundled libmagic has been upgraded to file 5.48. Custom compiled magic databases that were generated by an older file version must be regenerated.

The bundled header at the tag defines `MAGIC_VERSION` as `548` ([ext/fileinfo/libmagic/magic.h L118](https://github.com/php/php-src/blob/php-8.6.0/ext/fileinfo/libmagic/magic.h#L118-L118)), and the extension reports the version in its `phpinfo()` section:

```php
<?php
(new ReflectionExtension('fileinfo'))->info();
```

```text

fileinfo

fileinfo support => enabled
libmagic => 5.48
```

Source: [UPGRADING L967-L968](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L967-L968)

#### TrueType fonts detected as font/ttf instead of font/sfnt

TrueType fonts are now detected with the MIME type `font/ttf` instead of `font/sfnt`. Code that compares the detected MIME type against `font/sfnt` must be updated.

The script builds a minimal sfnt header in memory, so it needs no font file:

```php
<?php
// A minimal sfnt header (TrueType version 1.0) followed by one table directory entry.
$font = "\x00\x01\x00\x00" . pack('nnnn', 1, 16, 0, 0) . 'head' . pack('NNN', 0, 28, 0);

$finfo = new finfo(FILEINFO_MIME_TYPE);
var_dump($finfo->buffer($font));
```

```text
string(8) "font/ttf"
```

Source: [UPGRADING L969](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L969-L969)

## Filter

### Filter: Changed functions

#### filter_var_array() return type narrowed to array|false

The declared return type of `filter_var_array()` has been narrowed from `array|false|null` to `array|false`. The function always establishes an array before filtering, so `null` was never returned. `filter_input_array()` is unaffected: it still returns `null` when the requested superglobal does not exist.

Signature at the tag: `filter_var_array(array $array, array|int $options = FILTER_DEFAULT, bool $add_empty = true): array|false` ([ext/filter/filter.stub.php L310-L313](https://github.com/php/php-src/blob/php-8.6.0/ext/filter/filter.stub.php#L310-L313)).

```php
<?php
echo 'filter_var_array():   ', (new ReflectionFunction('filter_var_array'))->getReturnType(), "\n";
echo 'filter_input_array(): ', (new ReflectionFunction('filter_input_array'))->getReturnType(), "\n";

var_dump(filter_var_array(['id' => '42', 'name' => 'x'], ['id' => FILTER_VALIDATE_INT]));
var_dump(filter_var_array([], FILTER_DEFAULT));
```

```text
filter_var_array():   array|false
filter_input_array(): array|false|null
array(1) {
  ["id"]=>
  int(42)
}
array(0) {
}
```

Source: [UPGRADING L722-L725](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L722-L725)

## FTP

### FTP: Backward incompatible changes

- **`ftp_nb_fget()`, `ftp_nb_fput()`, `ftp_nb_get()` and `ftp_nb_put()` during a transfer.** These functions now throw an `Error` when the connection is already transferring, instead of emitting a warning and returning `false`. `ftp_close()` already throws on the same condition. Source: [UPGRADING L55-L58](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L55-L58)

Details: `backward-incompatible-changes.md`.

## GD

### GD: Backward incompatible changes

- **Array arguments of `imagesetstyle()`, `imagefilter()` and `imagecrop()`.** These functions filter the types and values of their array arguments and raise a `TypeError` or `ValueError` accordingly. Source: [UPGRADING L61-L62](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L61-L62)
- **`$options` of `imageaffinematrixget()`.** The function now enforces the documented `array|float` type for the `$options` parameter, including the corresponding weak and strict typing behaviour. Source: [UPGRADING L63-L65](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L63-L65)

Details: `backward-incompatible-changes.md`.

### GD: Other changes

- **Buffered output in `imagebmp()`, `imagewbmp()`, `imagegd()` and `imagegd2()`.** These functions now buffer output when writing to PHP streams, which UPGRADING describes as significantly improving performance when writing images to files. Source: [UPGRADING L1147-L1149](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1147-L1149)
- **`imagegrabscreen()` and `imagegrabwindow()` on Windows.** Their performance has been improved on Windows. Source: [UPGRADING L1150-L1151](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1150-L1151)

Details: `other-changes.md`.

## GMP

### GMP: Backward incompatible changes

- **`gmp_fact()`.** Throws a `ValueError` if `$num` does not fit into an unsigned long. Source: [UPGRADING L68-L69](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L68-L69)
- **`gmp_pow()`, `gmp_binomial()`, `gmp_root()` and `gmp_rootrem()`.** Throw a `ValueError` if their second argument does not fit into an unsigned long. Source: [UPGRADING L70-L71](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L70-L71)
- **Shift and exponentiation operators on GMP objects.** The `<<`, `>>` and `**` operators now throw a `ValueError` when a GMP right operand is outside the unsigned long range, instead of silently truncating it. Source: [UPGRADING L72-L74](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L72-L74)
- **NUL bytes in GMP integer strings.** GMP integer string parsing now throws a `ValueError` for strings containing NUL bytes, instead of silently truncating them. Source: [UPGRADING L75-L76](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L75-L76)
- **`gmp_powm()` modulo by zero.** Now raises a `DivisionByZeroError` whose message includes the function name and the argument index (`$modulus`). Source: [UPGRADING L77-L78](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L77-L78)

Details: `backward-incompatible-changes.md`.

### GMP: New features

- **`gmp_powm_sec()`.** Added for side-channel quiet modular exponentiation. Requires GNU MP 5.0.0 or later; it is not available on official Windows builds, which use MPIR. Source: [UPGRADING L395-L397](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L395-L397)
- **`gmp_prevprime()`.** Returns the largest prime smaller than the given number. The optional `$definitely_prime` output parameter tells whether the returned number is definitely prime, as opposed to probably prime, and a `ValueError` is thrown if no such prime exists. Available only when PHP is built against GNU MP 6.3.0 or later; not available on official Windows builds, which use MPIR. Source: [UPGRADING L398-L403](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L398-L403)

Details: `new-features.md`.

### GMP: Deprecated

- **Float right operand that loses precision.** The `<<`, `>>` and `**` operators on GMP objects now emit a deprecation warning when converting a float right operand to int loses precision. Source: [UPGRADING L593-L595](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L593-L595)

Details: `deprecations.md`.

### GMP: New functions

- **`gmp_powm_sec()`.** Source: [UPGRADING L797](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L797-L797)
- **`gmp_prevprime()`.** Source: [UPGRADING L798](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L798-L798)

Details: `new-functions.md`.

## Hash

### Hash: Other changes

#### Bundled xxHash upgraded to 0.8.2

The version of xxHash bundled with the hash extension has been upgraded to 0.8.2. The bundled header at the tag defines `XXH_VERSION_MAJOR` `0`, `XXH_VERSION_MINOR` `8` and `XXH_VERSION_RELEASE` `2` ([ext/hash/xxhash/xxhash.h L476-L478](https://github.com/php/php-src/blob/php-8.6.0/ext/hash/xxhash/xxhash.h#L476-L478)).

Source: [UPGRADING L972](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L972-L972)

## Intl

### Intl: Backward incompatible changes

- **Non-stringable object as a time zone.** Passing a non-stringable object as a time zone to Intl APIs that accept time zone objects or strings now raises a `TypeError` instead of an `Error`. Source: [UPGRADING L81-L82](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L81-L82)
- **`IntlIterator::current()`.** Returns `null` when called before the iterator is positioned, or after the iterator becomes invalid, instead of exposing an undefined value. Source: [UPGRADING L83-L85](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L83-L85)
- **`IntlBreakIterator::getLocale()`.** Raises a `ValueError` when the type is neither `Locale::ACTUAL_LOCALE` nor `Locale::VALID_LOCALE`, instead of returning `false`. Source: [UPGRADING L86-L88](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L86-L88)
- **`MessageFormatter::parse()` and `parseMessage()`.** On 64-bit platforms they now return `PHP_INT_MIN` as `int`, rather than `float`, when parsing integer values. Source: [UPGRADING L89-L90](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L89-L90)
- **`IntlBreakIterator::getPartsIterator()`.** The `$type` parameter has been changed from `string` to `int` to match the underlying implementation. Source: [UPGRADING L91-L92](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L91-L92)
- **`UConverter::transcode()`.** Rejects `from_subst` and `to_subst` option values longer than 127 bytes, instead of silently truncating the length before passing it to ICU. Source: [UPGRADING L93-L95](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L93-L95)
- **`ResourceBundle::get()` and `resourcebundle_get()`.** Fallback-disabled resource lookups are now reported with `without fallback to <locale>` instead of the malformed `without fallback from to <locale>`. Source: [UPGRADING L96-L98](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L96-L98)
- **`IntlDateFormatter::parse()` / `datefmt_parse()` and `IntlDateFormatter::localtime()` / `datefmt_localtime()`.** They raise a `TypeError` when the offset argument is not of type `int`, instead of silently converting the value. On PHP 8.6.0 an unset or `null` variable, an integral float and a numeric string are still accepted as the offset; see `backward-incompatible-changes.md`. Source: [UPGRADING L99-L102](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L99-L102)
- **`Collator::sort()`, `collator_sort()`, `Collator::asort()` and `collator_asort()`.** UTF-8/UTF-16 conversion failures during comparison are now reported through the intl error mechanism and the function returns `false`; with `intl.use_exceptions` enabled they throw `IntlException`. Previously these paths emitted a warning and compared the value as an empty string. Source: [UPGRADING L103-L107](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L103-L107)

Details: `backward-incompatible-changes.md`.

### Intl: New features

- **`IntlDatePatternGenerator::getSkeleton()` and `IntlDatePatternGenerator::getBaseSkeleton()`.** New static methods that generate the unique skeleton and the base skeleton for a date/time pattern. Source: [UPGRADING L406-L408](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L406-L408)
- **`Locale::getDisplayKeyword()` and `Locale::getDisplayKeywordValue()`.** Added together with the function aliases `locale_get_display_keyword()` and `locale_get_display_keyword_value()`. Source: [UPGRADING L409-L412](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L409-L412), [RFC: Add Locale::getDisplayKeyword() and Locale::getDisplayKeywordValue()](https://wiki.php.net/rfc/getdisplaykeyword_and_getdisplaykeywordvalue)
- **`IntlNumberRangeFormatter` class.** Formats an interval of two numbers with a given skeleton, locale, collapse mode (`IntlNumberRangeFormatter::COLLAPSE_AUTO`, `COLLAPSE_NONE`, `COLLAPSE_UNIT`, `COLLAPSE_ALL`) and identity fallback (`IntlNumberRangeFormatter::IDENTITY_FALLBACK_SINGLE_VALUE`, `IDENTITY_FALLBACK_APPROXIMATELY_OR_SINGLE_VALUE`, `IDENTITY_FALLBACK_APPROXIMATELY`, `IDENTITY_FALLBACK_RANGE`). It is supported as of ICU 63. Source: [UPGRADING L413-L422](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L413-L422)
- **`SpoofChecker::areBidiConfusable()`.** Checks whether two strings are confusable for a given text direction; the direction constants `SpoofChecker::LTR` and `SpoofChecker::RTL` are added with it. It is supported as of ICU 74. Source: [UPGRADING L423-L426](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L423-L426)
- **`SpoofChecker::getBidiSkeleton()`.** Generates a confusable skeleton for a given text direction. It is supported as of ICU 74. Source: [UPGRADING L427-L428](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L427-L428)
- **`SpoofChecker::getSkeleton()`.** Generates a confusable skeleton for a given string. Source: [UPGRADING L429-L430](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L429-L430)

Details: `new-features.md`.

### Intl: New functions

- **`grapheme_strrev()`.** Source: [UPGRADING L801-L802](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L801-L802), [RFC: grapheme_strrev: strrev for grapheme cluster](https://wiki.php.net/rfc/grapheme_strrev)
- **`IntlDatePatternGenerator::getSkeleton()`.** Source: [UPGRADING L803](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L803-L803)
- **`IntlDatePatternGenerator::getBaseSkeleton()`.** Source: [UPGRADING L804](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L804-L804)
- **`Locale::getDisplayKeyword()` and `Locale::getDisplayKeywordValue()`.** Source: [UPGRADING L805-L806](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L805-L806), [RFC: Add Locale::getDisplayKeyword() and Locale::getDisplayKeywordValue()](https://wiki.php.net/rfc/getdisplaykeyword_and_getdisplaykeywordvalue)
- **`SpoofChecker::areBidiConfusable()`.** Source: [UPGRADING L807](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L807-L807)
- **`SpoofChecker::getBidiSkeleton()`.** Source: [UPGRADING L808](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L808-L808)
- **`SpoofChecker::getSkeleton()`.** Source: [UPGRADING L809](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L809-L809)

Details: `new-functions.md`.

### Intl: New classes and interfaces

- **`IntlNumberRangeFormatter`.** New class. Source: [UPGRADING L904](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L904-L904)

Details: `new-classes.md`.

### Intl: Other changes

- **`IntlCalendar::getAvailableLocales()` and `IntlDateFormatter::localtime()` / `datefmt_localtime()` performance.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1154-L1156](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1154-L1156)
- **`transliterator_list_ids()` and `resourcebundle_locales()` performance.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1157-L1158](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1157-L1158)
- **`IntlChar::enumCharTypes()` performance.** Callback invocation has been optimized. Source: [UPGRADING L1159](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1159-L1159)

Details: `other-changes.md`.

## IO

### IO: New features

- **Polling API.** A new polling API has been added. UPGRADING lists its classes (`Io\Poll\Context`, `Io\Poll\Watcher` and the other `Io\...` types, plus `StreamPollHandle`) under the `Standard` label; see "Standard: New classes and interfaces" below. Source: [UPGRADING L433-L434](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L433-L434), [RFC: Polling API](https://wiki.php.net/rfc/poll_api)

Details: `new-features.md`.

## JSON

### JSON: New features

- **Error location in JSON error messages.** The messages returned by `json_last_error_msg()` and the `JsonException` message now contain extra information about the location of the error. Source: [UPGRADING L437-L438](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L437-L438)

Details: `new-features.md`.

### JSON: Other changes

- **Encoding performance.** The performance of encoding arrays and objects has been improved. Source: [UPGRADING L1162](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1162-L1162)
- **`JSON_PRETTY_PRINT` performance.** Indentation generation in `json_encode()` is faster when `JSON_PRETTY_PRINT` is used. Source: [UPGRADING L1163-L1164](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1163-L1164)

Details: `other-changes.md`.

## LDAP

### LDAP: Changed functions

#### ldap_free_result() return type narrowed to true

The declared return type of `ldap_free_result()` has been narrowed from `bool` to `true`. The function already always returned `true`, so only the declaration changes.

Signature at the tag: `ldap_free_result(LDAP\Result $result): true` ([ext/ldap/ldap.stub.php L662](https://github.com/php/php-src/blob/php-8.6.0/ext/ldap/ldap.stub.php#L662-L662)).

The example needs the ldap extension. It only reads the declared return type, so no LDAP server is involved:

```php
<?php
echo (new ReflectionFunction('ldap_free_result'))->getReturnType(), "\n";
```

```text
true
```

Source: [UPGRADING L728-L729](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L728-L729)

## LibXML

### LibXML: Other changes

- **libxml2 2.15.3 in the official Windows builds.** The libxml2 library used by the official Windows builds has been upgraded to version 2.15.3. As a result, `DOMDocument::$documentURI` for documents loaded from a local file now contains a native filesystem path instead of a file URI. Source: [UPGRADING L1100-L1103](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1100-L1103)

Details: `other-changes.md`.

## MBstring

UPGRADING spells this label `MBstring` in the backward incompatible changes section and `Mbstring` elsewhere; both are collected here.

### MBstring: Backward incompatible changes

- **Unicode 18.0 data tables.** The Unicode data tables have been updated to Unicode 18.0. Source: [UPGRADING L110](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L110-L110)

Details: `backward-incompatible-changes.md`.

### MBstring: Deprecated

- **Mbregex.** Mbregex has been deprecated, because the underlying Oniguruma library is no longer maintained. Source: [UPGRADING L598-L600](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L598-L600), [RFC: Oniguruma maintenance end and end of mbregex](https://wiki.php.net/rfc/eol-oniguruma)
- **Objects passed to `mb_convert_variables()`.** Passing objects to `mb_convert_variables()` is deprecated. Source: [UPGRADING L601-L602](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L601-L602), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_vars_parameter_of_mb_convert_variables)

Details: `deprecations.md`.

### MBstring: Other changes

- **`mbstring.detect_order` changed at runtime.** Changing the `mbstring.detect_order` INI directive with `ini_set()` now updates the internal detection order used by `mb_detect_order()`; previously runtime changes had no effect. Setting the directive to `NULL` or an empty string at runtime leaves the previously configured detection order unchanged. Source: [UPGRADING L1077-L1081](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1077-L1081)
- **`mb_str_pad()` performance.** The performance of `mb_str_pad()` has been improved. Source: [UPGRADING L1167](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1167-L1167)

Details and an executed example for `mbstring.detect_order`: `other-changes.md`.

## MySQLi

### MySQLi: Deprecated

- **`mysqli_get_charset()` and `mysqli::get_charset()`.** Both are deprecated. Source: [UPGRADING L605-L606](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L605-L606), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_mysqli_get_charset)
- **`mysqli_stmt_init()`, `mysqli::stmt_init()` and the `mysqli_stmt` constructor without `$query`.** The function, the method, and calling the `mysqli_stmt` constructor without providing the `$query` parameter are deprecated. Source: [UPGRADING L607-L610](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L607-L610), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_mysqlistmt_init)

Details: `deprecations.md`.

### MySQLi: Changed functions

#### mysqli_get_charset() return structure without the comment element

The structure returned by `mysqli_get_charset()` no longer contains the undocumented `comment` element. UPGRADING also states that the value of "charsetnr" is now set to a constant `0`, because this number was an implementation detail that should not have been exposed to the public.

At the tag the function returns an object with exactly these properties ([ext/mysqli/mysqli_nonapi.c L1032-L1040](https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli_nonapi.c#L1032-L1040)):

| Property | Value |
| --- | --- |
| `charset` | character set name |
| `collation` | collation name |
| `dir` | always an empty string |
| `min_length` | minimum character length of the character set |
| `max_length` | maximum character length of the character set |
| `number` | always `0` |
| `state` | always `1` |

The property that carries the constant `0` is named `number` in the returned object; "charsetnr" is the wording used by UPGRADING. The same change applies to the `mysqli::get_charset()` method, which is an alias of the function ([ext/mysqli/mysqli.stub.php L796-L801](https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli.stub.php#L796-L801)). Both are deprecated in PHP 8.6 (see "MySQLi: Deprecated").

No example is given: the function needs a connection to a MySQL server.

Source: [UPGRADING L732-L735](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L732-L735)

### MySQLi: New functions

- **`mysqli::quote_string()` and `mysqli_quote_string()`.** Source: [UPGRADING L812-L813](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L812-L813), [RFC: New function mysqli_quote_string](https://wiki.php.net/rfc/mysqli_quote_string)

Details: `new-functions.md`.

### MySQLi: New constants

PHP 8.6.0 adds one global constant to the mysqli extension:

- `MYSQLI_OPT_COMPRESS`

The constant takes its value from the client library's `MYSQL_OPT_COMPRESS` option ([ext/mysqli/mysqli.stub.php L61-L65](https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli.stub.php#L61-L65)) and is accepted by `mysqli_options()` / `mysqli::options()` as an integer option ([ext/mysqli/mysqli_api.c L1155-L1170](https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli_api.c#L1155-L1170)).

The example needs the mysqli extension. It sets the option on a handle that is not connected, so no server is contacted:

```php
<?php
var_dump(MYSQLI_OPT_COMPRESS);

// Options are set on an initialised handle before connecting; no server is contacted here.
$mysqli = mysqli_init();
var_dump($mysqli->options(MYSQLI_OPT_COMPRESS, 1));
```

```text
int(1)
bool(true)
```

Source: [UPGRADING L993](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L993-L993)

### MySQLi: Other changes

- **`MYSQLI_OPT_COMPRESS` constant.** The UPGRADING section "Other Changes to Extensions" announces the new constant `MYSQLI_OPT_COMPRESS`; it is documented under "MySQLi: New constants" above. Source: [UPGRADING L975](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L975-L975)
- **`mysqli.default_port` validation.** The `mysqli.default_port` INI directive now checks the validity of its value, which should be between 0 and 65535 inclusive. Source: [UPGRADING L1084-L1085](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1084-L1085)

Details and an executed example for `mysqli.default_port`: `other-changes.md`.

## Opcache

### Opcache: Other changes

- **`opcache.jit_debug` flag `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC`.** `opcache.jit_debug` accepts a new flag, `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC`. When it is used along with `ZEND_JIT_DEBUG_TRACE_EXIT_INFO`, the source of exit points is printed in the exit info output, in debug builds. Source: [UPGRADING L1088-L1090](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1088-L1090)

Details for the INI flag: `other-changes.md`.

#### JIT supported for ZTS builds on Apple Silicon

The OPcache JIT is now supported for thread-safe (ZTS) builds on Apple Silicon. NEWS at the tag records the same change as "Re-enable JIT for ZTS builds on Apple Silicon" ([NEWS L483](https://github.com/php/php-src/blob/php-8.6.0/NEWS#L483-L483)).

No example is given: the change only affects ZTS builds running on Apple Silicon.

Source: [UPGRADING L978](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L978-L978)

## OpenSSL

### OpenSSL: New features

- **TLS session resumption for streams.** New stream context options `session_data`, `session_new_cb`, `session_cache`, `session_cache_size`, `session_timeout`, `session_id_context`, `session_get_cb`, `session_remove_cb` and `num_tickets` allow saving and restoring client sessions across requests, implementing custom server-side session storage, and controlling session cache behaviour. Source: [UPGRADING L441-L447](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L441-L447), [RFC: TLS Session Resumption Support for Streams](https://wiki.php.net/rfc/tls_session_resumption_api)
- **TLS external PSK for streams.** New stream context options `psk_client_cb` and `psk_server_cb` allow setting and receiving a PSK. Source: [UPGRADING L448-L449](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L448-L449)
- **TLS 1.3 early data (0-RTT) for streams.** Clients send early data with the `early_data` context option; servers accept it with `max_early_data` and receive it through the `early_data_cb` callback. The outcome is reported as `'accepted'`, `'rejected'` or `'not_sent'` in the `early_data` key of the `crypto` array of `stream_get_meta_data()`. Source: [UPGRADING L450-L454](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L450-L454)

Details: `new-features.md`.

### OpenSSL: Changed functions

#### openssl_x509_parse() criticalExtensions element

The array returned by `openssl_x509_parse()` now contains a `criticalExtensions` element that lists all critical certificate extensions.

At the tag the element is a list of extension names, using the same names as the keys of the `extensions` element, and it is added only when the certificate has at least one critical extension ([ext/openssl/openssl.c L1514-L1560](https://github.com/php/php-src/blob/php-8.6.0/ext/openssl/openssl.c#L1514-L1560)). Check for the key with `isset()` or `??` before reading it.

The example parses a self-signed test certificate for `example.test` whose `basicConstraints` and `keyUsage` extensions are marked critical:

```php
<?php
$certificate = <<<PEM
-----BEGIN CERTIFICATE-----
MIIBrDCCAVGgAwIBAgIUHhr7GfItkRVcmMWotS/iCjKwvWgwCgYIKoZIzj0EAwIw
FzEVMBMGA1UEAwwMZXhhbXBsZS50ZXN0MCAXDTI2MTEzMDA3NDQ1OFoYDzIxMjYx
MTA2MDc0NDU4WjAXMRUwEwYDVQQDDAxleGFtcGxlLnRlc3QwWTATBgcqhkjOPQIB
BggqhkjOPQMBBwNCAATPDLvTj9GJ/v87K+fNiTnEbI+0nZlTgY+kDFQJrkTc5MD7
E9NnQv58sUGrbRM6K2fQlKPlbvVRgt993jTh/I3Lo3kwdzAdBgNVHQ4EFgQUcJ1Q
rmglxYnRSIy4378e1VXS0eQwHwYDVR0jBBgwFoAUcJ1QrmglxYnRSIy4378e1VXS
0eQwDAYDVR0TAQH/BAIwADAOBgNVHQ8BAf8EBAMCB4AwFwYDVR0RBBAwDoIMZXhh
bXBsZS50ZXN0MAoGCCqGSM49BAMCA0kAMEYCIQDR0Tfb34O4itiSOb36E6CQAUL1
z2AgVfRi2bR/VTmG0gIhAKfPaZbsITYenpq8u3lvcZ2KtKMMgsadUgVOSHvCSY1P
-----END CERTIFICATE-----
PEM;

$info = openssl_x509_parse($certificate);

var_dump(array_keys($info['extensions']));
var_dump($info['criticalExtensions']);
```

```text
array(5) {
  [0]=>
  string(20) "subjectKeyIdentifier"
  [1]=>
  string(22) "authorityKeyIdentifier"
  [2]=>
  string(16) "basicConstraints"
  [3]=>
  string(8) "keyUsage"
  [4]=>
  string(14) "subjectAltName"
}
array(2) {
  [0]=>
  string(16) "basicConstraints"
  [1]=>
  string(8) "keyUsage"
}
```

Source: [UPGRADING L738-L739](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L738-L739)

#### openssl_sign() and openssl_verify() $salt_length parameter

`openssl_sign()` and `openssl_verify()` have an additional optional argument `$salt_length`, which controls the RSA-PSS salt length when `OPENSSL_PKCS1_PSS_PADDING` is used. It accepts an explicit length or one of the new `OPENSSL_RSA_PSS_SALTLEN_*` constants.

Signatures at the tag ([ext/openssl/openssl.stub.php L694-L701](https://github.com/php/php-src/blob/php-8.6.0/ext/openssl/openssl.stub.php#L694-L701)):

- `openssl_sign(string $data, &$signature, $private_key, string|int $algorithm = OPENSSL_ALGO_SHA1, int $padding = 0, int $salt_length = OPENSSL_RSA_PSS_SALTLEN_AUTO): bool`
- `openssl_verify(string $data, string $signature, $public_key, string|int $algorithm = OPENSSL_ALGO_SHA1, int $padding = 0, int $salt_length = OPENSSL_RSA_PSS_SALTLEN_AUTO): int|false`

Behaviour in the implementation at the tag ([ext/openssl/openssl.c L4512-L4536](https://github.com/php/php-src/blob/php-8.6.0/ext/openssl/openssl.c#L4512-L4536)):

- `$salt_length` is applied only when `$padding` is `OPENSSL_PKCS1_PSS_PADDING` and the key is an RSA or RSA-PSS key.
- The default, `OPENSSL_RSA_PSS_SALTLEN_AUTO`, keeps the OpenSSL default salt length.
- If OpenSSL rejects the value, a warning `Could not set RSA-PSS salt length` is emitted and the call fails.

The example signs with a salt as long as the SHA-256 digest (32 bytes) and verifies with several expectations: the matching constant and the explicit length `32` succeed, a wrong length `20` fails, and the default succeeds. It then signs with `OPENSSL_RSA_PSS_SALTLEN_MAX`, which a verifier that requires the digest length rejects:

```php
<?php
$key = openssl_pkey_new(['private_key_type' => OPENSSL_KEYTYPE_RSA, 'private_key_bits' => 2048]);
$public = openssl_pkey_get_details($key)['key'];
$data = 'payload';
$pss = OPENSSL_PKCS1_PSS_PADDING;

// Sign with a salt as long as the digest: 32 bytes for SHA-256.
var_dump(openssl_sign($data, $signature, $key, OPENSSL_ALGO_SHA256, $pss, OPENSSL_RSA_PSS_SALTLEN_DIGEST));

var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss, OPENSSL_RSA_PSS_SALTLEN_DIGEST));
var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss, 32));
var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss, 20));
var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss));

// Sign with the longest salt the key allows; a verifier expecting the digest length rejects it.
var_dump(openssl_sign($data, $signature, $key, OPENSSL_ALGO_SHA256, $pss, OPENSSL_RSA_PSS_SALTLEN_MAX));
var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss, OPENSSL_RSA_PSS_SALTLEN_MAX));
var_dump(openssl_verify($data, $signature, $public, OPENSSL_ALGO_SHA256, $pss, OPENSSL_RSA_PSS_SALTLEN_DIGEST));
```

```text
bool(true)
int(1)
int(1)
int(0)
int(1)
bool(true)
int(1)
int(0)
```

Source: [UPGRADING L740-L743](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L740-L743)

### OpenSSL: New classes and interfaces

- **`Openssl\OpensslException`.** New class. Source: [UPGRADING L907](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L907-L907)
- **`Openssl\Session`.** New class. Source: [UPGRADING L908-L909](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L908-L909), [RFC: TLS Session Resumption Support for Streams](https://wiki.php.net/rfc/tls_session_resumption_api)
- **`Openssl\Psk`.** New class. Source: [UPGRADING L910](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L910-L910)

Details: `new-classes.md`.

### OpenSSL: New constants

PHP 8.6.0 adds three global constants to the openssl extension. They are the named values accepted by the `$salt_length` parameter of `openssl_sign()` and `openssl_verify()`:

- `OPENSSL_RSA_PSS_SALTLEN_DIGEST`
- `OPENSSL_RSA_PSS_SALTLEN_AUTO`
- `OPENSSL_RSA_PSS_SALTLEN_MAX`

Each takes its value from the OpenSSL macro of the same name without the `OPENSSL_` prefix: `RSA_PSS_SALTLEN_DIGEST`, `RSA_PSS_SALTLEN_AUTO` and `RSA_PSS_SALTLEN_MAX` ([ext/openssl/openssl.stub.php L326-L340](https://github.com/php/php-src/blob/php-8.6.0/ext/openssl/openssl.stub.php#L326-L340)).

```php
<?php
foreach ([
    'OPENSSL_RSA_PSS_SALTLEN_DIGEST',
    'OPENSSL_RSA_PSS_SALTLEN_AUTO',
    'OPENSSL_RSA_PSS_SALTLEN_MAX',
] as $name) {
    echo $name, ' = ', defined($name) ? var_export(constant($name), true) : '(not defined)', "\n";
}
```

```text
OPENSSL_RSA_PSS_SALTLEN_DIGEST = -1
OPENSSL_RSA_PSS_SALTLEN_AUTO = -2
OPENSSL_RSA_PSS_SALTLEN_MAX = -3
```

Source: [UPGRADING L996-L998](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L996-L998)

### OpenSSL: Other changes

- **OpenSSL 4 in the official Windows builds.** The OpenSSL library used by the official Windows builds has been upgraded to OpenSSL 4. Source: [UPGRADING L1106-L1107](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1106-L1107)

Details: `other-changes.md`.

## PCNTL

### PCNTL: Backward incompatible changes

- **`pcntl_alarm()`.** Raises a `ValueError` if the seconds argument is lower than zero or greater than the platform's `UINT_MAX`. Source: [UPGRADING L113-L114](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L113-L114)
- **`pcntl_exec()`.** Raises a `ValueError` if the `$args` argument is not a list array. Source: [UPGRADING L115-L116](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L115-L116)

Details: `backward-incompatible-changes.md`.

## PCRE

### PCRE: Backward incompatible changes

- **`preg_grep()` on PCRE execution errors.** `preg_grep()` now returns `false` instead of a partial array when a PCRE execution error occurs, for example malformed UTF-8 input with the `/u` modifier. This is consistent with the other `preg_*` functions. Source: [UPGRADING L119-L121](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L119-L121)

Details: `backward-incompatible-changes.md`.

## PDO_DBLIB

### PDO_DBLIB: Changed functions

#### PDO_DBLIB liveness check for persistent connections

When persistent connections are used, there is now a liveness check in the constructor.

At the tag the driver registers a `check_liveness` handler, `dblib_handle_check_liveness()`, which reports the connection as dead when DB-Library's `dbdead()` says so ([ext/pdo_dblib/dblib_driver.c L432-L441](https://github.com/php/php-src/blob/php-8.6.0/ext/pdo_dblib/dblib_driver.c#L432-L441)). NEWS records the change as "Added dblib_handle_check_liveness handler" ([NEWS L522](https://github.com/php/php-src/blob/php-8.6.0/NEWS#L522-L522)).

No example is given: the check needs a database server reachable through pdo_dblib.

Source: [UPGRADING L746-L747](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L746-L747)

## PDO_PGSQL

### PDO_PGSQL: New features

- **`Pdo\Pgsql::ATTR_CHUNK_SIZE`.** The number of rows a statement fetches per chunk. A value of 1 or more enters the lazy fetch mode of `PDO::ATTR_PREFETCH => 0`; setting `PDO::ATTR_PREFETCH` replaces the chunk size, and statements prepared with neither attribute fall back to the value set on the connection. Requires libpq 17 or later. Source: [UPGRADING L457-L462](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L457-L462)

Details: `new-features.md`.

## PGSQL

### PGSQL: Backward incompatible changes

- **`pg_fetch_object()` error reporting.** The `ValueError` for a non-empty `$constructor_args` on a class without a constructor is now reported on the `$constructor_args` argument instead of `$class`. Errors raised when the requested class is not instantiable (abstract class, interface, enum) now surface before the row is fetched. Source: [UPGRADING L124-L128](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L124-L128)

Details: `backward-incompatible-changes.md`.

## Phar

### Phar: Backward incompatible changes

- **`Phar::mungServer()` with an invalid value.** An invalid argument value is no longer silently ignored. UPGRADING says a `ValueError` is raised; on PHP 8.6.0 the exception thrown is a `PharException` (see the note below). Source: [UPGRADING L131-L132](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L131-L132)
- **`Phar::addEmptyDir()` and `/.phar` paths.** `Phar::addEmptyDir()` now rejects `/.phar` paths in addition to `.phar` paths, and raises the same `BadMethodCallException` for attempts to create the reserved magic `.phar` directory through that form. This is a change only when upgrading from PHP 8.5.7 or earlier; PHP 8.5.8 has the same fix ([NEWS L1110-L1112 at php-8.5.13](https://github.com/php/php-src/blob/php-8.5.13/NEWS#L1110-L1112)). Source: [UPGRADING L133-L135](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L133-L135)
- **`Phar::addEmptyDir()` and names that share the `.phar` prefix.** Non-magic names that merely share the `.phar` prefix are now treated as ordinary directories. This is a change only when upgrading from PHP 8.5.7 or earlier; PHP 8.5.8 has the same fix ([NEWS L1110-L1112 at php-8.5.13](https://github.com/php/php-src/blob/php-8.5.13/NEWS#L1110-L1112)). Source: [UPGRADING L136-L137](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L136-L137)
- **Automatic Phar detection on include.** Files are only automatically interpreted as Phar archives when included if `.phar` occurs as an extension in the filename component of their paths. Previously it could occur in a directory name or as part of an extension such as `.pharma`. Source: [UPGRADING L138-L141](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L138-L141)

Details: `backward-incompatible-changes.md`.

> Source disagreement for `Phar::mungServer()`: UPGRADING names `ValueError`, but the implementation at the tag throws `PharException` for an invalid value ([ext/phar/phar_object.c L886-L905](https://github.com/php/php-src/blob/php-8.6.0/ext/phar/phar_object.c#L886-L905)), and the test `ext/phar/tests/invalid_string_phar_mungserver.phpt` expects `PharException`. The run below on PHP 8.6.0 confirms the implementation. `PharException` is not a `ValueError`, so catch `PharException`.

```php
<?php
try {
    Phar::mungServer(['NOT_A_SERVER_VARIABLE']);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
    var_dump($e instanceof ValueError);
}
```

```text
PharException: Invalid value passed to Phar::mungServer(), expecting an array of any of these strings: PHP_SELF, REQUEST_URI, SCRIPT_FILENAME, SCRIPT_NAME
bool(false)
```

### Phar: New features

- **`SplFileInfo::getMTime()` and `SplFileInfo::getPathname()` overrides in the buildFrom functions.** Overriding the `getMTime()` and `getPathname()` methods of `SplFileInfo` now influences the result of the phar buildFrom family of functions, which makes it possible to override the timestamps and names of files. Source: [UPGRADING L465-L467](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L465-L467)

Details: `new-features.md`.

### Phar: Changed functions

#### Phar::mungServer() accepts reference values

`Phar::mungServer()` now supports reference values: an element of the `$variables` array may be a PHP reference to a string. At the tag each element is dereferenced before it is checked ([ext/phar/phar_object.c L886-L891](https://github.com/php/php-src/blob/php-8.6.0/ext/phar/phar_object.c#L886-L891)).

Signature at the tag: `Phar::mungServer(array $variables): void` ([ext/phar/phar_object.stub.php L237](https://github.com/php/php-src/blob/php-8.6.0/ext/phar/phar_object.stub.php#L237-L237)). The accepted strings are `PHP_SELF`, `REQUEST_URI`, `SCRIPT_FILENAME` and `SCRIPT_NAME`.

```php
<?php
$name = 'REQUEST_URI';
$variables = ['PHP_SELF', &$name];

Phar::mungServer($variables);
echo "accepted\n";
```

```text
accepted
```

Source: [UPGRADING L750](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L750-L750)

### Phar: Other changes

- **Phar directory iteration.** Temporary allocations have been reduced when iterating Phar directories. Source: [UPGRADING L1170](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1170-L1170)

Details: `other-changes.md`.

## Readline

### Readline: Changed functions

#### readline_completion_function() return type is true

`readline_completion_function()` now declares `true` as its return type. The function assigns a static callback and then tests whether the assignment landed, which is a tautology; an invalid callback throws a `TypeError` during parameter parsing, before the function body is reached.

Signature at the tag: `readline_completion_function(callable $callback): true` ([ext/readline/readline.stub.php L32](https://github.com/php/php-src/blob/php-8.6.0/ext/readline/readline.stub.php#L32-L32)).

```php
<?php
echo (new ReflectionFunction('readline_completion_function'))->getReturnType(), "\n";
var_dump(readline_completion_function(fn (string $input, int $index) => []));
```

```text
true
bool(true)
```

Source: [UPGRADING L753-L756](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L753-L756)

## Reflection

### Reflection: Deprecated

- **`ReflectionProperty::setValue()` with an object of the wrong class.** For an instance property, calling it with an object that is not an instance of the class on which the property was declared is deprecated. Static-property writes may still pass `null` or an object of any class as the first argument; see the executed example in `deprecations.md`. Source: [UPGRADING L613-L615](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L613-L615), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionpropertysetvalue_and_reflectionpropertysetrawvalue_with_wrong_types)
- **`ReflectionProperty::setRawValue()` with an object of the wrong class.** Calling it with an object that is not an instance of the class on which the property was declared is deprecated. Source: [UPGRADING L616-L618](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L616-L618), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionpropertysetvalue_and_reflectionpropertysetrawvalue_with_wrong_types)
- **`ReflectionMethod::invoke()` and `ReflectionMethod::invokeArgs()` with an object for a static method.** Calling either with an object and a static method is deprecated. Source: [UPGRADING L619-L621](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L619-L621), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_reflectionmethodinvoke_and_reflectionmethodinvokeargs_with_objects_for_static_methods)

Details: `deprecations.md`.

### Reflection: Changed functions

#### ReflectionClassConstant::__toString() and ReflectionConstant::__toString() print true and false

The output of `ReflectionClassConstant::__toString()` and `ReflectionConstant::__toString()` for constants with boolean values now uses `true` and `false` rather than `1` and an empty string. This also affects other ways of printing class constants, for example `ReflectionClass::__toString()`. Code that parses or compares this text output must be updated.

```php
<?php
const DEBUG_MODE = false;
const VERBOSE = true;

class Feature
{
    public const ENABLED = true;
    public const HIDDEN = false;
}

echo new ReflectionClassConstant(Feature::class, 'ENABLED');
echo new ReflectionClassConstant(Feature::class, 'HIDDEN');
echo new ReflectionConstant('VERBOSE');
echo new ReflectionConstant('DEBUG_MODE');
```

```text
Constant [ public bool ENABLED ] { true }
Constant [ public bool HIDDEN ] { false }
Constant [ bool VERBOSE ] { true }
Constant [ bool DEBUG_MODE ] { false }
```

Source: [UPGRADING L759-L763](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L759-L763)

### Reflection: New functions

- **`ReflectionConstant::inNamespace()`.** Source: [UPGRADING L816](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L816-L816)
- **`ReflectionProperty::isReadable()` and `ReflectionProperty::isWritable()`.** Source: [UPGRADING L817-L818](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L817-L818), [RFC: isReadable/Writable reflection methods](https://wiki.php.net/rfc/isreadable-iswriteable)
- **`ReflectionParameter::getDocComment()`.** Source: [UPGRADING L819-L820](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L819-L820), [RFC: DocComments For Function Parameters](https://wiki.php.net/rfc/parameter-doccomments)
- **`ReflectionAttribute::inNamespace()`.** Source: [UPGRADING L821](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L821-L821)
- **`ReflectionAttribute::getNamespaceName()`.** Source: [UPGRADING L822](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L822-L822)
- **`ReflectionAttribute::getShortName()`.** Source: [UPGRADING L823](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L823-L823)

Details: `new-functions.md`.

## Session

### Session: Backward incompatible changes

- **NUL bytes in `session.cookie_path`, `session.cookie_domain` and `session.cache_limiter`.** Setting any of them to a value containing NUL bytes now emits a warning and leaves the setting unchanged. Previously NUL bytes were silently accepted: for `cookie_path` and `cookie_domain` this caused the SAPI to drop the `Set-Cookie` header, and for `cache_limiter` the value was silently truncated at the NUL byte. Source: [UPGRADING L144-L148](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L144-L148)
- **`session_module_name()`.** A `ValueError` is thrown if `$name` is a string containing NUL bytes. Source: [UPGRADING L149-L150](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L149-L150)
- **`session_encode()` for empty sessions.** It now returns an empty string instead of `false` for empty sessions, and returns `false` only when the session data could not be encoded. That mainly happens with the default serialization handler if a key contains the pipe character `|`. Source: [UPGRADING L151-L154](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L151-L154)
- **`session.lazy_write` and empty sessions.** When `session.lazy_write` is enabled and the handler implements `SessionUpdateTimestampHandlerInterface`, sessions that were read as empty and remain empty at write time now trigger `updateTimestamp()` instead of `write()`. Custom handlers that rely on `write()` being called with empty data (for example to destroy the session) should implement the same logic in `updateTimestamp()`. Source: [UPGRADING L155-L162](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L155-L162)
- **Secure defaults for three session INI settings.** `session.use_strict_mode` is now `1` (was `0`), `session.cookie_httponly` is now `1` (was `0`), and `session.cookie_samesite` is now `"Lax"` (was unset). Applications that need the previous behaviour must set these directives explicitly; cross-site POST submissions that depend on the session cookie need `session.cookie_samesite` set to `"None"` together with `session.cookie_secure` set to `1`. Source: [UPGRADING L163-L180](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180), [RFC: Secure Session Configuration Defaults](https://wiki.php.net/rfc/session_security_defaults)
- **`SessionHandler::validateId()`.** The method has been added and delegates to the configured save handler. A subclass that declares `validateId()` without a return type now emits a deprecation notice for the tentative `bool` return type, and a subclass that overrides `open()` without calling `parent::open()` keeps its previous behaviour and emits a warning when an ID is validated. Source: [UPGRADING L181-L186](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L181-L186)

Details: `backward-incompatible-changes.md`. The new session INI defaults are also shown with executed output in `other-changes.md`.

### Session: Deprecated

- **Session handler objects without `create_sid()` and `validateId()`.** It is deprecated to pass an object to `session_set_save_handler()` that does not implement the `create_sid()` and `validateId()` methods. Source: [UPGRADING L624-L626](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L624-L626), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_passing_a_sessionhandler_object_to_session_set_save_handler_which_does_not_contain_the_create_sid_and_validateid_methods)
- **`SessionHandlerInterface` implementations without `create_sid()` or `validateId()`.** A deprecation is emitted when `SessionHandlerInterface` is implemented on a class that does not define the `create_sid()` or `validateId()` methods, as those will be moved from `SessionUpdateTimestampHandlerInterface` and `SessionIdInterface` to `SessionHandlerInterface`. `UPGRADING` calls this a deprecation; PHP 8.6.0 reports it as a `Warning` (`E_WARNING`), see `deprecations.md`. Source: [UPGRADING L627-L631](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L627-L631), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_passing_a_sessionhandler_object_to_session_set_save_handler_which_does_not_contain_the_create_sid_and_validateid_methods)

Details: `deprecations.md`.

## Shmop

### Shmop: Backward incompatible changes

- **`shmop_open()` key range.** Raises a `ValueError` when the `$key` argument is outside the platform's `key_t` range, instead of passing a truncated key to the operating system. Source: [UPGRADING L189-L191](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L189-L191)

Details: `backward-incompatible-changes.md`.

## SimpleXML

### SimpleXML: Backward incompatible changes

- **NUL bytes in `SimpleXMLElement::__construct()` `$data`.** The constructor now raises a `ValueError` when the `$data` argument contains NUL bytes, matching `simplexml_load_file()`. With `$dataIsURL` set it previously truncated the path at the first NUL byte; without it the string went to libxml, which with default options rejects a NUL on current versions but accepts the truncated document on older ones and under `LIBXML_RECOVER`. Source: [UPGRADING L194-L199](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L194-L199)

Details: `backward-incompatible-changes.md`.

## SNMP

### SNMP: New features

- **More SNMPv3 security protocols.** `AES192`, `AES192C`, `AES256` and `AES256C` can be used as SNMPv3 security protocols if the underlying library supports them. Source: [UPGRADING L470-L472](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L470-L472), [RFC: SNMP improvements for encryption protocols, mib reset, and controlling output](https://wiki.php.net/rfc/snmp_improvements_2026#increase_the_number_of_snmpv3_security_protocols_supported)
- **Resetting the MIB tree.** The MIB tree can be reset with the new `snmp_init_mib()` function. Source: [UPGRADING L473-L475](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L473-L475), [RFC: SNMP improvements for encryption protocols, mib reset, and controlling output](https://wiki.php.net/rfc/snmp_improvements_2026#allow_the_snmp_mib_to_be_reset)
- **MIB parsing and output controls.** Additional MIB parsing and output control functionality is exposed through the functions `snmp_set_mib_option()`, `snmp_set_output_option()` and `snmp_set_string_output_format()`, the `SNMP` properties `$numeric_index`, `$numeric_timeticks`, `$extended_index`, `$dont_print_units`, `$escape_quotes` and `$print_hex_text`, and the methods `SNMP::setOidOutputFormat()` and `SNMP::setStringOutputFormat()`. Source: [UPGRADING L476-L482](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L476-L482), [RFC: SNMP improvements for encryption protocols, mib reset, and controlling output](https://wiki.php.net/rfc/snmp_improvements_2026#implement_more_mib_parsing_and_value_output_controls)

Details: `new-features.md`.

### SNMP: New functions

- **`snmp_init_mib()`.** Source: [UPGRADING L826](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L826-L826)
- **`snmp_set_mib_option()`.** Source: [UPGRADING L827](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L827-L827)
- **`snmp_set_output_option()`.** Source: [UPGRADING L828](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L828-L828)
- **`snmp_set_string_output_format()`.** Source: [UPGRADING L829](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L829-L829)

Details: `new-functions.md`.

### SNMP: New classes and interfaces

- **Enums `Snmp\Mib`, `Snmp\OidOutput`, `Snmp\Output` and `Snmp\StringOutput`.** Four new enums. Source: [UPGRADING L913-L916](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L913-L916)

Details: `new-classes.md`.

## SOAP

### SOAP: Backward incompatible changes

- **`classmap` option with integer keys.** The `classmap` option of `SoapClient` and `SoapServer` now rejects arrays containing integer keys; previously sparse integer-keyed and mixed-keyed arrays could be accepted. `SoapClient` throws a `TypeError` for non-array `classmap` options and a `ValueError` for arrays containing integer keys, also when the `exceptions` option is disabled. Source: [UPGRADING L202-L206](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L202-L206)
- **Out-of-range integers in WSDL / XML Schema.** WSDL/XML Schema parsing now rejects out-of-range integer values for occurrence constraints and integer restriction facets. Negative `minOccurs` and `maxOccurs` values are rejected as well. Source: [UPGRADING L207-L209](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L207-L209)
- **SOAP encoding error messages.** Encoding errors now report the affected type or failing operation in the error message instead of the generic `Encoding: Violation of encoding rules` message. Code that compares the exact message may need to be updated. Source: [UPGRADING L210-L213](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L210-L213)

Details: `backward-incompatible-changes.md`.

### SOAP: New features

- **`keep_headers` option of `SoapClient`.** It is now possible to specify which headers a `SoapClient` should redact when importing a WSDL from a host different from the original. By default the `Authorization`, `Proxy-Authorization` and `Cookie` headers are redacted; the `keep_headers` key in the options array passed as the second argument to `SoapClient::__construct()` names the headers that should be kept. Source: [UPGRADING L485-L490](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L485-L490)

Details: `new-features.md`.

## Sockets

### Sockets: Backward incompatible changes

- **`socket_set_option()` with `SO_ATTACH_REUSEPORT_CBPF`: argument types.** The call now requires an `int` `$value` and a `$level` of `SOL_SOCKET`. Any other value type throws a `TypeError` instead of being coerced, and any other level raises a warning and returns `false`. Source: [UPGRADING L216-L219](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L216-L219)
- **`socket_set_option()` with `SO_ATTACH_REUSEPORT_CBPF` and a `$value` of `0`.** This now detaches the reuseport filter through `SO_DETACH_REUSEPORT_BPF`. It previously used `SO_DETACH_BPF`, an alias of `SO_DETACH_FILTER`, which left the reuseport program attached. Source: [UPGRADING L220-L223](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L220-L223)

Details: `backward-incompatible-changes.md`.

### Sockets: Changed functions

#### socket_addrinfo_lookup() $error_code parameter

`socket_addrinfo_lookup()` has an additional optional argument `$error_code`. When the optional fourth argument is supplied, its variable receives the error code on failure, even if it was initially `null` or unset. The code is one of the `EAI_*` constants; successful lookups leave the variable unchanged.

Signature at the tag: `socket_addrinfo_lookup(string $host, ?string $service = null, array $hints = [], &$error_code = null): array|false` ([ext/sockets/sockets.stub.php L2325-L2330](https://github.com/php/php-src/blob/php-8.6.0/ext/sockets/sockets.stub.php#L2325-L2330)). The parameter is passed by reference. At the tag it is assigned only when the lookup fails ([ext/sockets/sockets.c L2905-L2909](https://github.com/php/php-src/blob/php-8.6.0/ext/sockets/sockets.c#L2905-L2909)), so a successful lookup leaves the variable as it was; the example shows this in its second call.

The example needs the sockets extension. `AI_NUMERICHOST` forbids name resolution, so it runs without network access:

```php
<?php
$hints = ['ai_flags' => AI_NUMERICHOST];
$error_code = null;

// Fails: the host is not a numeric address and resolution is forbidden.
var_dump(socket_addrinfo_lookup('not-an-ip-address', null, $hints, $error_code));
var_dump($error_code === EAI_NONAME);

// Succeeds: the variable still holds the code of the earlier failure.
var_dump(count(socket_addrinfo_lookup('127.0.0.1', null, $hints, $error_code)) > 0);
var_dump($error_code === EAI_NONAME);
```

```text
bool(false)
bool(true)
bool(true)
bool(true)
```

Source: [UPGRADING L766-L768](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L766-L768)

#### socket_cmsg_space() return type narrowed to int

The declared return type of `socket_cmsg_space()` has been narrowed from `?int` to `int`. Every failure path has thrown a `ValueError` since PHP 8.0, so `null` was never returned.

Signature at the tag: `socket_cmsg_space(int $level, int $type, int $num = 0): int` ([ext/sockets/sockets.stub.php L2323](https://github.com/php/php-src/blob/php-8.6.0/ext/sockets/sockets.stub.php#L2323-L2323)).

The example needs the sockets extension:

```php
<?php
echo (new ReflectionFunction('socket_cmsg_space'))->getReturnType(), "\n";
var_dump(socket_cmsg_space(SOL_SOCKET, SCM_RIGHTS, 1));

try {
    socket_cmsg_space(SOL_SOCKET, SCM_RIGHTS, -1);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

```text
int
int(24)
ValueError: socket_cmsg_space(): Argument #3 ($num) must be greater than or equal to 0
```

Source: [UPGRADING L769-L771](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L769-L771)

### Sockets: New constants

PHP 8.6.0 adds twenty global constants to the sockets extension:

- `TCP_USER_TIMEOUT` (Linux only)
- `AF_UNSPEC`
- `EAI_BADFLAGS`
- `EAI_NONAME`
- `EAI_AGAIN`
- `EAI_FAIL`
- `EAI_NODATA`
- `EAI_FAMILY`
- `EAI_SOCKTYPE`
- `EAI_SERVICE`
- `EAI_ADDRFAMILY`
- `EAI_SYSTEM`
- `EAI_OVERFLOW`
- `EAI_INPROGRESS`
- `EAI_CANCELED`
- `EAI_NOTCANCELED`
- `EAI_ALLDONE`
- `EAI_INTR`
- `EAI_IDN_ENCODE`
- `SO_DETACH_REUSEPORT_BPF` (Linux only)

The `EAI_*` constants are the error codes that `socket_addrinfo_lookup()` stores in its new `$error_code` parameter. `SO_DETACH_REUSEPORT_BPF` is the option now used when `socket_set_option()` is called with `SO_ATTACH_REUSEPORT_CBPF` and a `$value` of `0` (see "Sockets: Backward incompatible changes").

In the stub file every one of these constants is wrapped in a preprocessor check for the C macro of the same name, so a constant exists only on platforms whose system headers define that macro. `EAI_ADDRFAMILY` falls back to the value of `EAI_FAMILY` when the platform defines only the latter (the `EAI_*` block is at [ext/sockets/sockets.stub.php L2078-L2205](https://github.com/php/php-src/blob/php-8.6.0/ext/sockets/sockets.stub.php#L2078-L2205)). Use `defined()` before relying on one of them in portable code.

The example needs the sockets extension. The values are those of the Linux build it ran on; they come from the system headers and differ between platforms:

```php
<?php
foreach ([
    'TCP_USER_TIMEOUT',
    'AF_UNSPEC',
    'EAI_BADFLAGS',
    'EAI_NONAME',
    'EAI_AGAIN',
    'EAI_FAIL',
    'EAI_NODATA',
    'EAI_FAMILY',
    'EAI_SOCKTYPE',
    'EAI_SERVICE',
    'EAI_ADDRFAMILY',
    'EAI_SYSTEM',
    'EAI_OVERFLOW',
    'EAI_INPROGRESS',
    'EAI_CANCELED',
    'EAI_NOTCANCELED',
    'EAI_ALLDONE',
    'EAI_INTR',
    'EAI_IDN_ENCODE',
    'SO_DETACH_REUSEPORT_BPF',
] as $name) {
    echo $name, ' = ', defined($name) ? var_export(constant($name), true) : '(not defined)', "\n";
}
```

```text
TCP_USER_TIMEOUT = 18
AF_UNSPEC = 0
EAI_BADFLAGS = -1
EAI_NONAME = -2
EAI_AGAIN = -3
EAI_FAIL = -4
EAI_NODATA = -5
EAI_FAMILY = -6
EAI_SOCKTYPE = -7
EAI_SERVICE = -8
EAI_ADDRFAMILY = -9
EAI_SYSTEM = -11
EAI_OVERFLOW = -12
EAI_INPROGRESS = -100
EAI_CANCELED = -101
EAI_NOTCANCELED = -102
EAI_ALLDONE = -103
EAI_INTR = -104
EAI_IDN_ENCODE = -105
SO_DETACH_REUSEPORT_BPF = 68
```

Source: [UPGRADING L1001-L1020](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1001-L1020)

## Sodium

### Sodium: Backward incompatible changes

- **`ValueError` for out-of-range password hashing arguments.** `sodium_crypto_pwhash()`, `sodium_crypto_pwhash_str()`, `sodium_crypto_pwhash_scryptsalsa208sha256()` and `sodium_crypto_pwhash_scryptsalsa208sha256_str()` now throw `ValueError` instead of `SodiumException` when an argument is out of range, such as an opslimit or memlimit below the documented minimum. `SodiumException` is still thrown for internal libsodium failures. Source: [UPGRADING L226-L232](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L226-L232)

Details: `backward-incompatible-changes.md`.

### Sodium: New functions

- **IPcrypt functions.** `sodium_crypto_ipcrypt_keygen()`, `sodium_crypto_ipcrypt_encrypt()`, `sodium_crypto_ipcrypt_decrypt()`, `sodium_crypto_ipcrypt_nd_keygen()`, `sodium_crypto_ipcrypt_nd_encrypt()`, `sodium_crypto_ipcrypt_nd_decrypt()`, `sodium_crypto_ipcrypt_ndx_keygen()`, `sodium_crypto_ipcrypt_ndx_encrypt()`, `sodium_crypto_ipcrypt_ndx_decrypt()`, `sodium_crypto_ipcrypt_pfx_keygen()`, `sodium_crypto_ipcrypt_pfx_encrypt()` and `sodium_crypto_ipcrypt_pfx_decrypt()`. Source: [UPGRADING L832-L843](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L832-L843)
- **`sodium_bin2ip()` and `sodium_ip2bin()`.** Source: [UPGRADING L844-L845](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L844-L845)
- **XOF functions.** `sodium_crypto_xof_shake128()`, `sodium_crypto_xof_shake128_init()`, `sodium_crypto_xof_shake128_update()`, `sodium_crypto_xof_shake128_squeeze()`, `sodium_crypto_xof_shake256()`, `sodium_crypto_xof_shake256_init()`, `sodium_crypto_xof_shake256_update()`, `sodium_crypto_xof_shake256_squeeze()`, `sodium_crypto_xof_turboshake128()`, `sodium_crypto_xof_turboshake128_init()`, `sodium_crypto_xof_turboshake128_update()`, `sodium_crypto_xof_turboshake128_squeeze()`, `sodium_crypto_xof_turboshake256()`, `sodium_crypto_xof_turboshake256_init()`, `sodium_crypto_xof_turboshake256_update()` and `sodium_crypto_xof_turboshake256_squeeze()`. Source: [UPGRADING L846-L861](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L846-L861)
- **X-Wing KEM functions.** `sodium_crypto_kem_keypair()`, `sodium_crypto_kem_seed_keypair()`, `sodium_crypto_kem_secretkey()`, `sodium_crypto_kem_publickey()`, `sodium_crypto_kem_enc()` and `sodium_crypto_kem_dec()` expose the X-Wing KEM (hybrid ML-KEM768+X25519, libsodium's recommended KEM). Available when PHP is built against libsodium >= 1.0.22. Source: [UPGRADING L862-L866](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L862-L866)
- **ML-KEM768 functions.** `sodium_crypto_kem_mlkem768_keypair()`, `sodium_crypto_kem_mlkem768_seed_keypair()`, `sodium_crypto_kem_mlkem768_secretkey()`, `sodium_crypto_kem_mlkem768_publickey()`, `sodium_crypto_kem_mlkem768_enc()` and `sodium_crypto_kem_mlkem768_dec()` expose the ML-KEM768 (FIPS 203) KEM. Available when PHP is built against libsodium >= 1.0.22. Source: [UPGRADING L867-L873](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L867-L873)

Details: `new-functions.md`.

### Sodium: New classes and interfaces

- **XOF state classes.** `SodiumCryptoXofShake128State`, `SodiumCryptoXofShake256State`, `SodiumCryptoXofTurboshake128State` and `SodiumCryptoXofTurboshake256State`. Source: [UPGRADING L919-L922](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L919-L922)

Details: `new-classes.md`.

### Sodium: New constants

PHP 8.6.0 adds thirty-two global constants to the sodium extension.

IPcrypt:

- `SODIUM_CRYPTO_IPCRYPT_BYTES`
- `SODIUM_CRYPTO_IPCRYPT_KEYBYTES`
- `SODIUM_CRYPTO_IPCRYPT_ND_KEYBYTES`
- `SODIUM_CRYPTO_IPCRYPT_ND_TWEAKBYTES`
- `SODIUM_CRYPTO_IPCRYPT_ND_INPUTBYTES`
- `SODIUM_CRYPTO_IPCRYPT_ND_OUTPUTBYTES`
- `SODIUM_CRYPTO_IPCRYPT_NDX_KEYBYTES`
- `SODIUM_CRYPTO_IPCRYPT_NDX_TWEAKBYTES`
- `SODIUM_CRYPTO_IPCRYPT_NDX_INPUTBYTES`
- `SODIUM_CRYPTO_IPCRYPT_NDX_OUTPUTBYTES`
- `SODIUM_CRYPTO_IPCRYPT_PFX_KEYBYTES`
- `SODIUM_CRYPTO_IPCRYPT_PFX_BYTES`

XOF:

- `SODIUM_CRYPTO_XOF_SHAKE128_BLOCKBYTES`
- `SODIUM_CRYPTO_XOF_SHAKE128_STATEBYTES`
- `SODIUM_CRYPTO_XOF_SHAKE256_BLOCKBYTES`
- `SODIUM_CRYPTO_XOF_SHAKE256_STATEBYTES`
- `SODIUM_CRYPTO_XOF_TURBOSHAKE128_BLOCKBYTES`
- `SODIUM_CRYPTO_XOF_TURBOSHAKE128_STATEBYTES`
- `SODIUM_CRYPTO_XOF_TURBOSHAKE256_BLOCKBYTES`
- `SODIUM_CRYPTO_XOF_TURBOSHAKE256_STATEBYTES`

X-Wing KEM (libsodium >= 1.0.22):

- `SODIUM_CRYPTO_KEM_PUBLICKEYBYTES`
- `SODIUM_CRYPTO_KEM_SECRETKEYBYTES`
- `SODIUM_CRYPTO_KEM_CIPHERTEXTBYTES`
- `SODIUM_CRYPTO_KEM_SHAREDSECRETBYTES`
- `SODIUM_CRYPTO_KEM_SEEDBYTES`
- `SODIUM_CRYPTO_KEM_KEYPAIRBYTES`

ML-KEM768 (libsodium >= 1.0.22):

- `SODIUM_CRYPTO_KEM_MLKEM768_PUBLICKEYBYTES`
- `SODIUM_CRYPTO_KEM_MLKEM768_SECRETKEYBYTES`
- `SODIUM_CRYPTO_KEM_MLKEM768_CIPHERTEXTBYTES`
- `SODIUM_CRYPTO_KEM_MLKEM768_SHAREDSECRETBYTES`
- `SODIUM_CRYPTO_KEM_MLKEM768_SEEDBYTES`
- `SODIUM_CRYPTO_KEM_MLKEM768_KEYPAIRBYTES`

All four groups depend on the libsodium version PHP was built against. In the stub file each group, together with its functions and classes, is compiled only when the libsodium headers define the corresponding macro: `crypto_ipcrypt_KEYBYTES`, `crypto_xof_shake128_STATEBYTES`, `crypto_kem_PUBLICKEYBYTES` and `crypto_kem_mlkem768_PUBLICKEYBYTES` ([ext/sodium/libsodium.stub.php L804-L1090](https://github.com/php/php-src/blob/php-8.6.0/ext/sodium/libsodium.stub.php#L804-L1090)). UPGRADING states libsodium >= 1.0.22 for the two KEM groups; NEWS describes the IPcrypt and XOF APIs as "libsodium 1.0.21 IPcrypt and XOF APIs" ([NEWS L720-L724](https://github.com/php/php-src/blob/php-8.6.0/NEWS#L720-L724)).

The script below ran on a PHP 8.6.0 build linked against libsodium 1.0.18, where none of the new constants and functions exist. Check with `defined()` or `function_exists()` before using them:

```php
<?php
echo 'libsodium ', SODIUM_LIBRARY_VERSION, "\n";

foreach ([
    'SODIUM_CRYPTO_IPCRYPT_BYTES',
    'SODIUM_CRYPTO_XOF_SHAKE128_BLOCKBYTES',
    'SODIUM_CRYPTO_KEM_PUBLICKEYBYTES',
    'SODIUM_CRYPTO_KEM_MLKEM768_PUBLICKEYBYTES',
] as $constant) {
    echo $constant, ': ', defined($constant) ? 'defined' : 'not defined', "\n";
}

foreach (['sodium_crypto_ipcrypt_keygen', 'sodium_crypto_xof_shake128', 'sodium_crypto_kem_keypair', 'sodium_crypto_kem_mlkem768_keypair'] as $function) {
    echo $function, '(): ', function_exists($function) ? 'available' : 'not available', "\n";
}
```

```text
libsodium 1.0.18
SODIUM_CRYPTO_IPCRYPT_BYTES: not defined
SODIUM_CRYPTO_XOF_SHAKE128_BLOCKBYTES: not defined
SODIUM_CRYPTO_KEM_PUBLICKEYBYTES: not defined
SODIUM_CRYPTO_KEM_MLKEM768_PUBLICKEYBYTES: not defined
sodium_crypto_ipcrypt_keygen(): not available
sodium_crypto_xof_shake128(): not available
sodium_crypto_kem_keypair(): not available
sodium_crypto_kem_mlkem768_keypair(): not available
```

Source: [UPGRADING L1023-L1054](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1023-L1054)

## SPL

### SPL: Backward incompatible changes

- **`SplObjectStorage::getHash()` must not mutate storage.** `SplObjectStorage::getHash()` implementations may no longer mutate any `SplObjectStorage` instance. Attempting to do so now throws an `Error`. Source: [UPGRADING L235-L236](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L235-L236)
- **`SplFileObject::next()` without a prior `current()`.** `next()` now advances the stream when no prior `current()` call has cached a line, and a subsequent `current()` call returns the new line rather than the previous one. Source: [UPGRADING L237-L239](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L237-L239)
- **`SplFileObject::fgets()` no longer caches the line.** `fgets()` no longer caches the returned line for subsequent `current()` calls; `current()` now re-reads from the current stream position instead of returning the line `fgets()` just returned. Source: [UPGRADING L240-L242](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L240-L242)
- **`SplFileObject::next()` and `SplFileObject::seek()` past EOF.** `SplFileObject::next()` past EOF no longer increments `key()` without bound. `SplFileObject::seek()` past EOF now produces the same `key()` value as `SplTempFileObject`; the two previously returned different values. Source: [UPGRADING L243-L245](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L243-L245)
- **`DirectoryIterator::key()` and `DirectoryIterator::current()` return types.** `DirectoryIterator::key()` now returns `int|string`, and `DirectoryIterator::current()` returns `string|SplFileInfo|static`. Source: [UPGRADING L246-L247](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L246-L247)

Details: `backward-incompatible-changes.md`.

### SPL: Deprecated

- **`spl_classes()`.** Deprecated; use `ReflectionExtension::getClassNames()` instead. Source: [UPGRADING L634-L636](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L634-L636), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_spl_classes)
- **`spl_object_hash()`.** Deprecated; use `spl_object_id()` instead. Source: [UPGRADING L637-L639](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L637-L639), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_spl_object_hash)
- **`ArrayIterator` methods.** `ArrayIterator::getFlags()`, `ArrayIterator::setFlags()`, `ArrayIterator::asort()`, `ArrayIterator::ksort()`, `ArrayIterator::uasort()`, `ArrayIterator::uksort()`, `ArrayIterator::natsort()`, `ArrayIterator::natcasesort()`, `ArrayIterator::unserialize()` and `ArrayIterator::serialize()` are deprecated. Source: [UPGRADING L640-L651](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L640-L651), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_arrayiterator_methods_that_inherit_arrayobject_implementation)
- **`SplFileObject` CSV methods.** `SplFileObject::fgetcsv()`, `SplFileObject::fputcsv()`, `SplFileObject::setCsvControl()` and `SplFileObject::getCsvControl()` are deprecated. Source: [UPGRADING L652-L657](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L652-L657), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_splfileobject_csv_methods)

Details: `deprecations.md`.

## Standard

### Standard: Backward incompatible changes

- **`array_intersect()` string conversion.** With at least two arrays, `array_intersect()` now converts values to strings while scanning its inputs instead of during sort comparisons. This can change the number and order of conversion warnings and `__toString()` calls, which conversion exception is reached, and the result for stateful `__toString()` implementations. Argument types are validated before checking for empty arrays or converting values, so an invalid later argument can suppress conversion side effects from earlier arrays, and values are not converted if any input array is empty. Source: [UPGRADING L250-L257](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L250-L257)
- **`trim()`, `rtrim()` and `ltrim()` strip form feed.** Form feed (`\f`) has been added to the default trimmed characters of the three functions. Source: [UPGRADING L258-L260](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L258-L260), [RFC: Add Form Feed in Trim Functions](https://wiki.php.net/rfc/trim_form_feed)
- **`array_filter()`.** Raises a `ValueError` when an invalid `$mode` argument value is passed. Source: [UPGRADING L261-L262](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L261-L262)
- **`array_change_key_case()`.** Raises a `ValueError` when an invalid `$case` argument value is passed. Source: [UPGRADING L263-L264](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L263-L264)
- **`getenv()` and `putenv()`.** Raise a `ValueError` when the first argument contains NUL bytes. Source: [UPGRADING L265-L266](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L265-L266)
- **`dl()`.** Raises a `ValueError` when the `$extension_filename` argument contains NUL bytes. Source: [UPGRADING L267-L268](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L267-L268)
- **`openlog()`.** Raises a `ValueError` when the `$prefix` argument contains NUL bytes. Source: [UPGRADING L269-L270](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L269-L270)
- **`parse_str()`.** Raises a `ValueError` when the `$string` argument contains NUL bytes. Source: [UPGRADING L271-L272](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L271-L272)
- **`setlocale()`.** Raises a `ValueError` when a locale name contains NUL bytes, instead of silently truncating it. Arrays are now accepted only for the `$locales` argument: passing an array as a later variadic locale argument throws a `TypeError`, and passing any additional locale arguments when `$locales` is an array throws an `ArgumentCountError`. Source: [UPGRADING L273-L278](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L273-L278)
- **`linkinfo()`.** Raises a `ValueError` when the `$path` argument is empty. Source: [UPGRADING L279](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L279-L279)
- **`pathinfo()`.** Raises a `ValueError` when an invalid `$flags` argument value is passed. Source: [UPGRADING L280-L281](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L280-L281)
- **`scandir()`.** Raises a `ValueError` when an invalid `$sorting_order` argument value is passed. Source: [UPGRADING L282-L283](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L282-L283)
- **`number_format()`.** Raises a `ValueError` when `$decimals` is outside the integer range, instead of silently clamping very large positive values. Source: [UPGRADING L284-L285](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L284-L285)
- **`sleep()`.** Raises a `ValueError` when `$seconds` is greater than the platform limit (`UINT_MAX` seconds, or `UINT_MAX / 1000` seconds on Windows), instead of allowing the value to overflow. Source: [UPGRADING L286-L288](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L286-L288)
- **`usleep()`.** Raises a `ValueError` when `$microseconds` is greater than `UINT_MAX`, instead of allowing the value to overflow. Source: [UPGRADING L289-L290](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L289-L290)
- **`proc_open()`.** Raises a `ValueError` when the `$cwd` argument contains NUL bytes. Source: [UPGRADING L291-L292](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L291-L292)
- **`base_convert()`, `bindec()`, `hexdec()` and `octdec()`.** They now raise a notice when they cannot precisely convert the given number. Source: [UPGRADING L293-L294](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L293-L294)
- **NUL bytes in `$filename` of file status functions.** `fileperms()`, `fileinode()`, `filesize()`, `fileowner()`, `filegroup()`, `fileatime()`, `filemtime()`, `filectime()`, `filetype()`, `is_writable()`, `is_readable()`, `is_executable()`, `is_file()`, `is_dir()`, `is_link()`, `file_exists()`, `lstat()` and `stat()` now raise a `ValueError` when the `$filename` argument contains NUL bytes. Source: [UPGRADING L295-L314](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L295-L314)
- **`unpack()` endianness modifiers in format strings.** `unpack()` now reads a `<` or `>` immediately following a format code as an endianness modifier rather than as the first character of the element name. A format such as `s<value` now produces the key `value` instead of `<value`, and `C>name` raises a `ValueError` because the `C` format code accepts no endianness modifier; a name starting with these characters is unaffected when a repeater precedes it, as in `s1<value`. Source: [UPGRADING L315-L321](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L315-L321), [RFC: Add pack()/unpack() support for endianness modifiers on integers](https://wiki.php.net/rfc/pack-unpack-endianness-signed-integers-support)

Details: `backward-incompatible-changes.md`.

### Standard: New features

- **Endianness modifiers on integer format codes of `pack()` and `unpack()`.** Both functions accept the `<` and `>` endianness modifiers on the signed and unsigned integer format codes. Source: [UPGRADING L493-L495](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L493-L495), [RFC: Add pack()/unpack() support for endianness modifiers on integers](https://wiki.php.net/rfc/pack-unpack-endianness-signed-integers-support)
- **Endianness modifiers on float and double format codes of `pack()` and `unpack()`.** Both functions accept the `<` and `>` endianness modifiers on the float and double format codes. Source: [UPGRADING L496-L498](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L496-L498), [RFC: Add pack()/unpack() endianness modifiers for floating-point numbers](https://wiki.php.net/rfc/pack-unpack-float-endianness-modifier)

Details: `new-features.md`.

### Standard: Deprecated

- **`metaphone()`.** Deprecated; UPGRADING advises using a userland phonetic matching library instead. Source: [UPGRADING L660-L662](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L660-L662), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_metaphone_function)
- **More than 16 filters in a `php://filter` URL.** Using more than 16 filters in a `php://filter` URL without configuring the `filter.max_filter_count` stream context option now emits an `E_DEPRECATED` warning. Use `stream_filter_append()` or configure the option explicitly. Source: [UPGRADING L663-L666](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L663-L666), [RFC: Limit maximum number of filter chains](https://wiki.php.net/rfc/limit-maximum-number-of-filter-chains)
- **Objects passed to `array_walk()` and `array_walk_recursive()`.** Deprecated; use `get_object_vars()` on the object instead. Source: [UPGRADING L667-L669](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L667-L669), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_array_parameter_of_array_walk_and_array_walk_recursive)
- **Objects in `http_build_query()`.** Passing an object as the `$data` argument is deprecated, and so is the interpretation of object values within `$data` as arrays. Convert objects to arrays with `get_object_vars()` before calling the function. Source: [UPGRADING L670-L674](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L670-L674), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_data_parameter_of_http_build_query)
- **`is_double()`.** Deprecated; use `is_float()` instead. Source: [UPGRADING L675-L676](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L675-L676), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_double)
- **`is_long()` and `is_integer()`.** Deprecated; use `is_int()` instead. Source: [UPGRADING L677-L680](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L677-L680), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_integer), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_is_long)
- **`doubleval()`.** Deprecated; use `floatval()` instead. Source: [UPGRADING L681-L682](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L681-L682), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_doubleval)
- **`strcoll()`.** Deprecated; use `Collator::compare()` instead. Source: [UPGRADING L683-L684](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L683-L684), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_strcoll)
- **`SORT_LOCALE_STRING`.** The `SORT_LOCALE_STRING` constant for the family of sort functions is deprecated. Use `Collator::sort()`, `Collator::asort()` or `Collator::sortWithSortKeys()` instead. Source: [UPGRADING L685-L690](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L685-L690), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_sort_locale_string_flag_for_sort_functions)

Details: `deprecations.md`.

### Standard: Changed functions

#### header_register_callback() return type is true

`header_register_callback()` now declares `true` as its return type. It has not been able to return `false` since PHP 8.0.0, when passing an invalid callback started throwing a `TypeError` instead.

Signature at the tag: `header_register_callback(callable $callback): true` ([ext/standard/basic_functions.stub.php L1508](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/basic_functions.stub.php#L1508-L1508)).

```php
<?php
echo (new ReflectionFunction('header_register_callback'))->getReturnType(), "\n";
var_dump(header_register_callback(function () {}));

try {
    header_register_callback('no_such_function');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

```text
true
bool(true)
TypeError: header_register_callback(): Argument #1 ($callback) must be a valid callback, function "no_such_function" not found or invalid function name
```

Source: [UPGRADING L774-L776](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L774-L776)

#### register_tick_function() return type is true

`register_tick_function()` now declares `true` as its return type. It has always returned `true` on success; an invalid callback throws a `TypeError` during parameter parsing, before the function body is reached.

Signature at the tag: `register_tick_function(callable $callback, mixed ...$args): true` ([ext/standard/basic_functions.stub.php L2066](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/basic_functions.stub.php#L2066-L2066)).

```php
<?php
echo (new ReflectionFunction('register_tick_function'))->getReturnType(), "\n";
var_dump(register_tick_function(function () {}));

try {
    register_tick_function('no_such_function');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

```text
true
bool(true)
TypeError: register_tick_function(): Argument #1 ($callback) must be a valid callback, function "no_such_function" not found or invalid function name
```

Source: [UPGRADING L777-L779](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L777-L779)

#### ini_get_all() builtin_default_value element

When `$details` is `true`, `ini_get_all()` now includes a `builtin_default_value` element for each directive. It holds the built-in default value of the directive, or `null` if the directive has none, independent of values set in php.ini, on the command line, or at runtime.

Signature at the tag: `ini_get_all(?string $extension = null, bool $details = true): array|false` ([ext/standard/basic_functions.stub.php L2019-L2023](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/basic_functions.stub.php#L2019-L2023)).

In the example `precision` is changed at runtime to `3`: `local_value` follows the change, `builtin_default_value` stays at the compiled-in `14`. `error_append_string` has no built-in default, so its element is `null`:

```php
<?php
ini_set('precision', '3');

$all = ini_get_all(null, true);

// "precision" has a built-in default; the runtime change above does not affect it.
var_dump($all['precision']);

// "error_append_string" has no built-in default.
var_dump($all['error_append_string']['builtin_default_value']);

// With $details set to false each directive maps to its current value only.
var_dump(ini_get_all(null, false)['precision']);
```

```text
array(4) {
  ["global_value"]=>
  string(2) "14"
  ["local_value"]=>
  string(1) "3"
  ["builtin_default_value"]=>
  string(2) "14"
  ["access"]=>
  int(7)
}
NULL
string(1) "3"
```

Source: [UPGRADING L780-L783](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L780-L783)

#### fclose(), file_put_contents() and copy() return false when flushing or closing the stream fails

`fclose()`, `file_put_contents()` and `copy()` now return `false` when flushing or closing the stream fails. Previously such failures were silently ignored. Code that ignores these return values keeps working; code that checks them can now detect data that was written but could not be flushed.

NEWS records the change as the fix for bug #60110, "fclose(), file_put_contents(), copy() do not return false properly" ([NEWS L788-L789](https://github.com/php/php-src/blob/php-8.6.0/NEWS#L788-L789)).

The example registers a userland stream wrapper whose `stream_flush()` always reports failure. `fwrite()` succeeds, and each of the three functions returns `false`:

```php
<?php
class FailingFlush
{
    public $context;

    public function stream_open(string $path, string $mode): bool
    {
        return true;
    }

    public function stream_write(string $data): int
    {
        return strlen($data);
    }

    public function stream_read(int $count): string
    {
        return '';
    }

    public function stream_eof(): bool
    {
        return true;
    }

    public function stream_flush(): bool
    {
        return false; // every flush fails
    }
}

stream_wrapper_register('failing', FailingFlush::class);

$stream = fopen('failing://target', 'w');
var_dump(fwrite($stream, 'data'));
var_dump(fclose($stream));

var_dump(file_put_contents('failing://target', 'data'));
var_dump(copy('data://text/plain,data', 'failing://target'));
```

```text
int(4)
bool(false)
bool(false)
bool(false)
```

Source: [UPGRADING L784-L786](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L784-L786)

### Standard: New functions

- **`clamp()`.** Returns the given value if it is in range, otherwise the nearest bound. Source: [UPGRADING L876-L878](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L876-L878), [RFC: clamp](https://wiki.php.net/rfc/clamp_v2)
- **`stream_last_errors()` and `stream_clear_errors()`.** Source: [UPGRADING L879-L880](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L879-L880), [RFC: Stream Error Handling Improvements](https://wiki.php.net/rfc/stream_errors)
- **`stream_socket_get_crypto_status()`.** Source: [UPGRADING L881](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L881-L881)

Details: `new-functions.md`.

### Standard: New classes and interfaces

- **`enum SortDirection`.** New enum. Source: [UPGRADING L925-L926](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L925-L926), [RFC: enum SortDirection](https://wiki.php.net/rfc/sort_direction_enum)
- **Stream error types.** The classes `StreamError` and `StreamException` and the enums `StreamErrorStore`, `StreamErrorMode` and `StreamErrorCode`. Source: [UPGRADING L927-L932](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L927-L932), [RFC: Stream Error Handling Improvements](https://wiki.php.net/rfc/stream_errors)
- **Polling API types.** The classes `Io\Poll\Context` and `Io\Poll\Watcher`, the enums `Io\Poll\Backend` and `Io\Poll\Event`, the interface `Io\Poll\Handle`, the exception classes `Io\IoException`, `Io\Poll\PollException`, `Io\Poll\FailedPollOperationException`, `Io\Poll\FailedContextInitializationException`, `Io\Poll\FailedHandleAddException`, `Io\Poll\FailedWatcherModificationException`, `Io\Poll\FailedPollWaitException`, `Io\Poll\BackendUnavailableException`, `Io\Poll\InactiveWatcherException`, `Io\Poll\HandleAlreadyWatchedException` and `Io\Poll\InvalidHandleException`, and the class `StreamPollHandle`. Source: [UPGRADING L933-L950](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L933-L950), [RFC: Polling API](https://wiki.php.net/rfc/poll_api)

Details: `new-classes.md`.

### Standard: New constants

PHP 8.6.0 adds four global constants to the standard extension:

- `ARRAY_FILTER_USE_VALUE`
- `STREAM_CRYPTO_STATUS_NONE`
- `STREAM_CRYPTO_STATUS_WANT_READ`
- `STREAM_CRYPTO_STATUS_WANT_WRITE`

`ARRAY_FILTER_USE_VALUE` is the default value of the `$mode` parameter of `array_filter()` at the tag: `array_filter(array $array, ?callable $callback = null, int $mode = ARRAY_FILTER_USE_VALUE): array` ([ext/standard/basic_functions.stub.php L1887](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/basic_functions.stub.php#L1887-L1887)). The three `STREAM_CRYPTO_STATUS_*` constants ([ext/standard/file.stub.php L259-L273](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/file.stub.php#L259-L273)) are the crypto status values of a stream transport ([main/streams/php_stream_transport.h L190-L192](https://github.com/php/php-src/blob/php-8.6.0/main/streams/php_stream_transport.h#L190-L192)); the new function `stream_socket_get_crypto_status($stream): int` returns that status ([ext/standard/streamsfuncs.c L1646-L1655](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/streamsfuncs.c#L1646-L1655)).

```php
<?php
foreach ([
    'ARRAY_FILTER_USE_VALUE',
    'STREAM_CRYPTO_STATUS_NONE',
    'STREAM_CRYPTO_STATUS_WANT_READ',
    'STREAM_CRYPTO_STATUS_WANT_WRITE',
] as $name) {
    echo $name, ' = ', defined($name) ? var_export(constant($name), true) : '(not defined)', "\n";
}
```

```text
ARRAY_FILTER_USE_VALUE = 0
STREAM_CRYPTO_STATUS_NONE = 0
STREAM_CRYPTO_STATUS_WANT_READ = 1
STREAM_CRYPTO_STATUS_WANT_WRITE = 2
```

Source: [UPGRADING L1057-L1060](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1057-L1060)

### Standard: Other changes

- **Performance improvements.** UPGRADING lists improved performance for `addcslashes()` when generating octal escapes, sorting single-element arrays, `array_fill_keys()`, `array_intersect()`, `array_map()` with multiple arrays passed, `array_sum()` and `array_product()` for integer-only arrays, `array_unshift()`, `array_walk()`, `intval('+0b...', 2)` and `intval('0b...', 2)`, `pathinfo()` when requesting a single component, `str_split()`, `str_pad()`, and `str_repeat()` when the multiplier is 1. Source: [UPGRADING L1173-L1186](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1173-L1186)

Details: `other-changes.md`.

## Streams

### Streams: New features

- **Stream errors API.** A new stream errors API has been added, including new classes, enums, functions and internal API. It is controlled with the `error_mode`, `error_store` and `error_handler` stream context options. Source: [UPGRADING L501-L504](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L501-L504), [RFC: Stream Error Handling Improvements](https://wiki.php.net/rfc/stream_errors)
- **`filter.max_filter_count` context option.** A new stream context option for `php://filter` URLs. When set, opening the stream fails with a warning if the URL would add more filters than the configured value; negative values disable the check. Source: [UPGRADING L505-L509](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L505-L509), [RFC: Limit maximum number of filter chains](https://wiki.php.net/rfc/limit-maximum-number-of-filter-chains)
- **`so_reuseaddr` socket context option.** Allows disabling address reuse (`SO_REUSEADDR`) and explicitly uses `SO_EXCLUSIVEADDRUSE` on Windows. Source: [UPGRADING L510-L512](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L510-L512)
- **`so_keepalive`, `tcp_keepidle`, `tcp_keepintvl` and `tcp_keepcnt` socket context options.** They allow setting socket keepalive options. Source: [UPGRADING L513-L515](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L513-L515)
- **`so_linger` socket context option.** Sets `SO_LINGER` on TCP sockets. A positive value enables lingering for that many seconds, zero or a negative value disables it, and values above 65535 are clamped because the linger time is limited to an unsigned short on some platforms. Source: [UPGRADING L516-L519](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L516-L519)
- **`so_rcvbuf` and `so_sndbuf` socket context options.** They set the socket receive and send buffer sizes in bytes (`SO_RCVBUF` and `SO_SNDBUF`) on TCP and UDP sockets. The value must be an integer between 1 and 2147483647; any other value makes the stream creation fail. The operating system may round, cap or otherwise adjust the requested size, and may stop sizing that buffer automatically, so the size read back can differ from the one requested. Source: [UPGRADING L520-L526](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L520-L526)
- **Filtered streams as file descriptors for select.** Casting filtered streams as file descriptors for select is now allowed. Source: [UPGRADING L527](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L527-L527)
- **`write_seek_mode` filter parameter.** Implemented by `bzip2.*`, `zlib.*`, iconv and `convert.*` filters ([ext/standard/filters.c L1637-L1655](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/filters.c#L1637-L1655)). UPGRADING calls the last group "string stream filters"; `string.toupper` does not enforce this parameter in PHP 8.6.0, as described in `new-features.md`. It must be set through an associative array in which the key is `write_seek_mode` and the value is one of the strings `preserve`, `reset` or `strict`. Source: [UPGRADING L528-L531](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L528-L531)

Details: `new-features.md`.

## Sysvshm

### Sysvshm: Backward incompatible changes

- **`shm_attach()` key range.** Raises a `ValueError` when the `$key` argument is outside the platform's `key_t` range, instead of passing a truncated key to the operating system. Source: [UPGRADING L324-L326](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L324-L326)

Details: `backward-incompatible-changes.md`.

## URI

### URI: Backward incompatible changes

- **Order of validation errors in `Uri\WhatWg\Url`.** `__construct()`, `parse()` and the `with*()` methods of `Uri\WhatWg\Url`, and `Uri\WhatWg\UrlBuilder::build()`, now report validation errors in the order in which they are detected. This reverses the order of multiple errors compared to PHP 8.5. Source: [UPGRADING L329-L332](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L329-L332)
- **`$softErrors` of `Uri\WhatWg\Url::__construct()` on failure.** The constructor now sets `$softErrors` to an empty array when URL processing throws an exception, instead of preserving its value. URL validation errors remain available in the `Uri\WhatWg\InvalidUrlException::$errors` property. Source: [UPGRADING L333-L336](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L333-L336)

Details: `backward-incompatible-changes.md`.

### URI: New features

- **URI type detection.** Added `Uri\Rfc3986\Uri::getUriType()` and `Uri\WhatWg\Url::isSpecialScheme()`. Source: [UPGRADING L534-L535](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L534-L535), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#uri_type_detection)
- **Host type detection.** Added `Uri\Rfc3986\Uri::getHostType()` and `Uri\WhatWg\Url::getHostType()`. Source: [UPGRADING L536-L537](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L536-L537), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#host_type_detection)
- **URI building.** Added `Uri\Rfc3986\UriBuilder` and `Uri\WhatWg\UrlBuilder`. Source: [UPGRADING L538-L539](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L538-L539), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#uri_building)
- **Percent-encoding.** Added `Uri\WhatWg\url_percent_encode()`. Source: [UPGRADING L540-L541](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L540-L541), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#percent-encoding_support)

Details: `new-features.md`.

### URI: New functions

- **`Uri\Rfc3986\Uri::getUriType()` and `Uri\WhatWg\Url::isSpecialScheme()`.** Source: [UPGRADING L884-L885](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L884-L885), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#uri_type_detection)
- **`Uri\Rfc3986\Uri::getHostType()` and `Uri\WhatWg\Url::getHostType()`.** Source: [UPGRADING L886-L887](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L886-L887), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#host_type_detection)

Details: `new-functions.md`.

### URI: New classes and interfaces

- **`Uri\Rfc3986\UriBuilder` and `Uri\WhatWg\UrlBuilder`.** New classes. Source: [UPGRADING L953-L954](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L953-L954), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#uri_building)
- **`enum Uri\WhatWg\UrlPercentEncodingMode`.** New enum. Source: [UPGRADING L955-L956](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L955-L956), [RFC: Followup Improvements for ext/uri](https://wiki.php.net/rfc/uri_followup#percent-encoding_support)

Details: `new-classes.md`.

### URI: Other changes

- **`Uri\WhatWg\Url::parse()` performance.** Improved when collecting validation errors, by pre-allocating the error array. Source: [UPGRADING L1189-L1190](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1189-L1190)
- **`Uri\Rfc3986\Uri` allocations.** Allocations have been reduced when reading IPv6/IPvFuture hosts and paths. Source: [UPGRADING L1191-L1192](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1191-L1192)
- **Normalizing getters of `Uri\Rfc3986\Uri`.** Performance and memory consumption have been improved when using normalizing (non-raw) getters on already-normalized URIs. Source: [UPGRADING L1193-L1194](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1193-L1194)

Details: `other-changes.md`.

## Zip

### Zip: Backward incompatible changes

- **`ZipArchive::extractTo()`.** Raises a `TypeError` for the files argument if one or more of the entries is not a string. Source: [UPGRADING L339-L340](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L339-L340)
- **`ZipArchive::addGlob()` and `ZipArchive::addPattern()` option types.** They raise a `TypeError` when the `remove_all_path` option is not of type `bool`, or when the `comp_method`, `comp_flags` or `enc_method` options are not of type `int` (numeric strings are coerced), instead of emitting a warning. Source: [UPGRADING L341-L344](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L341-L344)
- **Serializing `ZipArchive`.** Serializing or unserializing a `ZipArchive` now throws an `Exception`. A subclass can override `__serialize()` and `__unserialize()` to round-trip through `ZipArchive::closeString()` and `ZipArchive::openString()`. Source: [UPGRADING L345-L347](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L345-L347)

Details: `backward-incompatible-changes.md`.

### Zip: Changed functions

#### zip_entry_close() return type narrowed to true

The declared return type of `zip_entry_close()` has been narrowed from `bool` to `true`. The function already always returned `true`, so only the declaration changes.

Signature at the tag: `zip_entry_close($zip_entry): true`. The stub marks the function `#[\Deprecated(since: '8.0')]` ([ext/zip/php_zip.stub.php L31-L35](https://github.com/php/php-src/blob/php-8.6.0/ext/zip/php_zip.stub.php#L31-L35)), which the example also shows.

The example needs the zip extension:

```php
<?php
$function = new ReflectionFunction('zip_entry_close');

echo $function->getReturnType(), "\n";
var_dump($function->isDeprecated());
```

```text
true
bool(true)
```

Source: [UPGRADING L789-L790](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L789-L790)

### Zip: New functions

- **`ZipArchive::openString()`.** Source: [UPGRADING L890](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L890-L890)
- **`ZipArchive::closeString()`.** Source: [UPGRADING L891](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L891-L891)

Details: `new-functions.md`.

### Zip: Other changes

- **`ZipArchive::addGlob()` and `ZipArchive::addPattern()` performance.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1197-L1198](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1197-L1198)
- **`ZipArchive::addFromString()`.** String copies are avoided. Source: [UPGRADING L1199](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1199-L1199)

Details: `other-changes.md`.

## Zlib

### Zlib: Backward incompatible changes

- **`deflate_init()` option types.** Raises a `TypeError` when the value for the option `level`, `memory`, `window` or `strategy` is not of type `int`. Source: [UPGRADING L350-L351](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L350-L351)
- **`inflate_init()` option types.** Raises a `TypeError` when the value for the option `window` is not of type `int`. Source: [UPGRADING L352-L353](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L352-L353)

Details: `backward-incompatible-changes.md`.

### Zlib: Deprecated

- **Objects as parameters of the zlib stream filters.** Passing an object as the parameter of the `zlib.deflate` and `zlib.inflate` stream filters is deprecated; use `get_object_vars()` on the object instead. Source: [UPGRADING L693-L695](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L693-L695), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_as_parameters_to_the_zlibinflate_and_zlibdeflate_stream_filters)
- **Objects as the options of `deflate_init()` and `inflate_init()`.** Passing an object as the options argument of `deflate_init()` and `inflate_init()` is deprecated; use `get_object_vars()` on the object instead. Source: [UPGRADING L696-L698](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L696-L698), [RFC: Deprecations for PHP 8.6](https://wiki.php.net/rfc/deprecations_php_8_6#passing_objects_for_options_parameter_of_deflate_init_and_inflate_init)

Details: `deprecations.md`.
