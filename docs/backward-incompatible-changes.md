# Backward incompatible changes in PHP 8.6

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This document covers every entry of section 1, "Backward Incompatible Changes" (lines 19-353), and section 8, "Removed Extensions and SAPIs" (lines 958-961), of the `UPGRADING` file at the php-src tag `php-8.6.0`. Entries are grouped by component in the order `UPGRADING` uses. Deprecations are in `deprecations.md`; an ordered upgrade procedure is in `migration-checklist.md`.

How the examples were produced:

- Every example is a complete script that was run on PHP 8.6.0 with `php -d error_reporting=E_ALL -d display_errors=1`, the script being read from standard input. This is why messages name the file as `Standard input code`.
- Every output block is copied from such a run. A block labelled "PHP 8.5.13" is the output of the same script on PHP 8.5.13.
- Examples under GD, GMP, Intl, PCNTL, Shmop, SOAP, Sockets, Sysvshm and Zip need that extension to be loaded.
- An item without an example could not be shown by a short self-contained script; the item states the reason, and its text then restates `UPGRADING` only.

## Removed

`UPGRADING` for PHP 8.6.0 names no removed function, class, constant, INI setting, extension or SAPI. Section 8, "Removed Extensions and SAPIs", is empty, and no entry of section 1 removes a function, constant or INI directive.

`UPGRADING` does not label any entry as a removal. The entries below are listed here because `UPGRADING` describes them as something that is no longer possible or no longer allowed:

- [Cloning COM variant objects](#cloning-com-variant-objects): `clone` on a `variant` object is no longer possible.
- [Automatic Phar detection when including files](#automatic-phar-detection-when-including-files): a `.phar` occurrence in a directory name, or as part of a longer extension, no longer makes an included file a Phar archive.
- [SplObjectStorage::getHash() must not mutate an SplObjectStorage](#splobjectstoragegethash-must-not-mutate-an-splobjectstorage): mutation from inside `getHash()` now throws.
- [ZipArchive serialization](#ziparchive-serialization): `serialize()` and `unserialize()` on a `ZipArchive` now throw.

One removal is recorded only in the `NEWS` file of the tag and not in `UPGRADING`: [LIBXML_XINCLUDE option of Dom\XMLDocument](#libxml_xinclude-option-of-domxmldocument), documented directly below.

Functionality that is deprecated in PHP 8.6 but still works is listed in `deprecations.md`.

### LIBXML_XINCLUDE option of Dom\XMLDocument

This change is not listed in `UPGRADING`. The `NEWS` file of the tag records it under DOM as "Removed LIBXML_XINCLUDE from valid options for XMLDocument, as it was a no-op."

Old behaviour: `LIBXML_XINCLUDE` was accepted in the `$options` argument (see the PHP 8.5.13 output below); `NEWS` describes it as a no-op.

New behaviour: passing `LIBXML_XINCLUDE` in `$options` to `Dom\XMLDocument::createFromString()` or `Dom\XMLDocument::createFromFile()` raises a `ValueError` that lists the allowed flags.

Affected: calls to these two methods that include `LIBXML_XINCLUDE` in the options.

```php
<?php
try {
    Dom\XMLDocument::createFromString('<root/>', LIBXML_XINCLUDE);
    echo "createFromString: accepted\n";
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

$path = tempnam(sys_get_temp_dir(), 'xml');
file_put_contents($path, '<root/>');
try {
    Dom\XMLDocument::createFromFile($path, LIBXML_XINCLUDE);
    echo "createFromFile: accepted\n";
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
unlink($path);
```

Output on PHP 8.6.0:

```text
ValueError: Dom\XMLDocument::createFromString(): Argument #2 ($options) contains invalid flags (allowed flags: LIBXML_RECOVER, LIBXML_NOENT, LIBXML_DTDLOAD, LIBXML_DTDATTR, LIBXML_DTDVALID, LIBXML_NOERROR, LIBXML_NOWARNING, LIBXML_NOBLANKS, LIBXML_NSCLEAN, LIBXML_NOCDATA, LIBXML_NONET, LIBXML_PEDANTIC, LIBXML_COMPACT, LIBXML_PARSEHUGE, LIBXML_BIGLINES)
ValueError: Dom\XMLDocument::createFromFile(): Argument #2 ($options) contains invalid flags (allowed flags: LIBXML_RECOVER, LIBXML_NOENT, LIBXML_DTDLOAD, LIBXML_DTDATTR, LIBXML_DTDVALID, LIBXML_NOERROR, LIBXML_NOWARNING, LIBXML_NOBLANKS, LIBXML_NSCLEAN, LIBXML_NOCDATA, LIBXML_NONET, LIBXML_PEDANTIC, LIBXML_COMPACT, LIBXML_PARSEHUGE, LIBXML_BIGLINES)
```

Output of the same script on PHP 8.5.13:

```text
createFromString: accepted
createFromFile: accepted
```

Source: https://github.com/php/php-src/blob/php-8.6.0/NEWS#L213-L214

## Core

### By-reference foreach and internal array pointers after array compaction

Old behaviour: a by-reference `foreach` could skip elements after array compaction. `UPGRADING` does not describe where an internal pointer on a deleted element ended up before; the PHP 8.5.13 output of the second example shows it.

New behaviour: by-reference `foreach` loops may now visit previously skipped elements after array compaction. Internal pointers on deleted elements now move to the next surviving element during copy-on-write.

Affected:

- `foreach ($array as &$value)` loops over an array that has deleted elements, when the loop body copies the array and then writes to it. The loop can now run for elements it did not reach on PHP 8.5.
- Code that calls `current()`, `key()` or `next()` on an array whose internal pointer rests on an element removed with `unset()`, after the array has been copied and written to.

Both scripts are adapted from php-src tests at the tag: `Zend/tests/array_dup_iterator_past_end.phpt` and `Zend/tests/array_dup_internal_pointer_hole.phpt`.

By-reference `foreach`: on PHP 8.6.0 the element appended inside the loop is visited; on PHP 8.5.13 it is not.

```php
<?php
$values = ['a' => 10, 'b' => 11, 'c' => 12, 'd' => 13];
unset($values['a'], $values['b']);

foreach ($values as $key => &$value) {
    echo "$key=>$value\n";
    if ($key === 'd') {
        // Copying and then writing separates the array and compacts its holes.
        $copy = $values;
        $values['e'] = 14;
    }
}
unset($value);
```

Output on PHP 8.6.0:

```text
c=>12
d=>13
e=>14
```

Output of the same script on PHP 8.5.13:

```text
c=>12
d=>13
```

Internal pointer: on PHP 8.6.0 the pointer of the written array is on `e`, the first surviving element; on PHP 8.5.13 it is on `g`.

```php
<?php
$values = ['a' => 10, 'b' => 11, 'c' => 12, 'd' => 13,
           'e' => 14, 'f' => 15, 'g' => 16, 'h' => 17];
next($values);
next($values);
// Leave the internal pointer on a deleted element.
unset($values['a'], $values['b'], $values['c'], $values['d']);

$copy = $values;
$values['i'] = 18; // copy-on-write duplication of the array

echo 'current: ', var_export(key($values), true), '=>', var_export(current($values), true), "\n";
next($values);
echo 'next: ', var_export(key($values), true), '=>', var_export(current($values), true), "\n";
echo 'copy current: ', var_export(key($copy), true), '=>', var_export(current($copy), true), "\n";
```

Output on PHP 8.6.0:

```text
current: 'e'=>14
next: 'f'=>15
copy current: 'e'=>14
```

Output of the same script on PHP 8.5.13:

```text
current: 'g'=>16
next: 'h'=>17
copy current: 'e'=>14
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L23-L25

### ?? and empty() on a magic property materialized by `__isset()`

Old behaviour: for `$object->prop ?? $default` and `empty($object->prop)` on an inaccessible property, PHP called `__isset()` and then `__get()`.

New behaviour: when `__isset()` has materialized the property by writing it into the object's property table, `__get()` is no longer called. The freshly written value is used directly. `isset()` is unaffected.

Affected: classes whose `__isset()` assigns the property it was asked about (lazy initialization inside `__isset()`) and whose `__get()` returns a different value or has side effects.

```php
<?php
#[AllowDynamicProperties]
class Lazy
{
    public function __isset(string $name): bool
    {
        echo "__isset($name)\n";
        $this->$name = 'written by __isset';
        return true;
    }

    public function __get(string $name): mixed
    {
        echo "__get($name)\n";
        return 'returned by __get';
    }
}

echo "-- ??\n";
var_dump((new Lazy)->value ?? 'default');

echo "-- empty()\n";
var_dump(empty((new Lazy)->value));

echo "-- isset()\n";
var_dump(isset((new Lazy)->value));
```

Output on PHP 8.6.0:

```text
-- ??
__isset(value)
string(18) "written by __isset"
-- empty()
__isset(value)
bool(false)
-- isset()
__isset(value)
bool(true)
```

Output of the same script on PHP 8.5.13:

```text
-- ??
__isset(value)
__get(value)
string(17) "returned by __get"
-- empty()
__isset(value)
__get(value)
bool(false)
-- isset()
__isset(value)
bool(true)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L26-L28

## COM

### Cloning COM variant objects

Old behaviour: `variant` objects could be cloned, with ill-defined behaviour.

New behaviour: it is no longer possible to clone `variant` objects.

Affected: code using the COM extension that applies `clone` to a `variant` object.

> Not executed: the COM extension (`ext/com_dotnet`) has only a Windows build configuration (`config.w32`) at the tag, and the examples in this document were not run on Windows. The script is the one in the php-src test `ext/com_dotnet/tests/variant_no_clone.phpt` (https://github.com/php/php-src/blob/php-8.6.0/ext/com_dotnet/tests/variant_no_clone.phpt), whose recorded expected output is `Error: Trying to clone an uncloneable object of class variant`.

```php
<?php

$v = new variant("123");

try {
    $v2 = clone $v;
    var_dump($v2);
} catch (Throwable $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L31-L32

## Curl

### CURLOPT_READFUNCTION callback return value

Old behaviour: `UPGRADING` does not describe the previous handling of other integer return values.

New behaviour: the callback registered with `CURLOPT_READFUNCTION` now throws a `ValueError` when it returns an integer other than `0`, `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE`.

Affected: read callbacks that return an arbitrary integer (for example a byte count) instead of the data string.

Adaptation: return the data as a string, or one of the three accepted integers. `CURL_READFUNC_ABORT` is a new constant in PHP 8.6.

```php
<?php
$target = tempnam(sys_get_temp_dir(), 'curl');

$ch = curl_init('file://' . $target);
curl_setopt($ch, CURLOPT_UPLOAD, true);
curl_setopt($ch, CURLOPT_READFUNCTION, fn($ch, $stream, $length) => 123);

try {
    curl_exec($ch);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

// Returning CURL_READFUNC_ABORT is accepted and aborts the transfer.
curl_setopt($ch, CURLOPT_READFUNCTION, fn($ch, $stream, $length) => CURL_READFUNC_ABORT);
var_dump(curl_exec($ch));
var_dump(curl_error($ch));

unlink($target);
```

Output on PHP 8.6.0:

```text
ValueError: The CURLOPT_READFUNCTION callback must return a string or CURL_READFUNC_ABORT or CURL_READFUNC_PAUSE
bool(false)
string(29) "operation aborted by callback"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L35-L37

## DOM

### DOM read-only properties are declared public private(set)

Old behaviour: properties documented as `@readonly`, for example `DOMNode::$nodeType`, `DOMDocument::$xmlEncoding`, `DOMEntity::$actualEncoding`, `DOMEntity::$encoding` and `DOMEntity::$version`, raised a readonly modification error when written from outside the class.

New behaviour: these properties are declared with asymmetric visibility (`public private(set)`). Writing to them from outside the class raises `Cannot modify private(set) property <class>::$<prop> from global scope`. `ReflectionProperty::isWritable()` reports these properties accurately.

Affected: code or tests that match the text of the error message, and reflection-based code that inspects these properties.

```php
<?php
$doc = new DOMDocument();
$doc->loadXML('<root/>');

try {
    $doc->xmlEncoding = 'UTF-8';
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    $doc->documentElement->nodeType = XML_TEXT_NODE;
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Error: Cannot modify private(set) property DOMDocument::$xmlEncoding from global scope
Error: Cannot modify private(set) property DOMNode::$nodeType from global scope
```

Output of the same script on PHP 8.5.13:

```text
Error: Cannot modify readonly property DOMDocument::$xmlEncoding
Error: Cannot modify readonly property DOMElement::$nodeType
```

`ReflectionProperty::isWritable()` does not exist on PHP 8.5.13, so the reflection view is shown for PHP 8.6.0 only:

```php
<?php
$doc = new DOMDocument();
$doc->loadXML('<root/>');

$property = new ReflectionProperty(DOMNode::class, 'nodeType');
var_dump($property->isReadOnly());
var_dump($property->isPrivateSet());
var_dump($property->isWritable(null, $doc->documentElement));
```

Output on PHP 8.6.0:

```text
bool(false)
bool(true)
bool(false)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L40-L47

### Dom\DtdNamedNodeMap array access with a negative index

Old behaviour: a negative integer index returned the first node.

New behaviour: array access on `Dom\DtdNamedNodeMap` objects returns `null` for negative integer indexes.

Affected: code that reads `$doctype->entities[...]` or `$doctype->notations[...]` with a computed index that can be negative.

```php
<?php
$doc = Dom\XMLDocument::createFromString('<!DOCTYPE root [<!ENTITY only "1">]><root/>');
$entities = $doc->doctype->entities;

var_dump($entities[0]?->nodeName);
var_dump($entities[-1]?->nodeName);
```

Output on PHP 8.6.0:

```text
string(4) "only"
NULL
```

Output of the same script on PHP 8.5.13:

```text
string(4) "only"
string(4) "only"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L48-L49

### Dom\DtdNamedNodeMap array access with an index above INT_MAX

Old behaviour: an integer index greater than `INT_MAX` overflowed to a smaller index.

New behaviour: array access on `Dom\DtdNamedNodeMap` objects raises a `ValueError` when the integer index is greater than `INT_MAX`.

Affected: code that passes unchecked large integers as an index.

```php
<?php
$doc = Dom\XMLDocument::createFromString('<!DOCTYPE root [<!ENTITY only "1">]><root/>');
$entities = $doc->doctype->entities;

try {
    var_dump($entities[2147483648]?->nodeName);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: must be between 0 and 2147483647
```

Output of the same script on PHP 8.5.13:

```text
string(4) "only"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L50-L52

## FTP

### ftp_nb_fget(), ftp_nb_fput(), ftp_nb_get() and ftp_nb_put() during a transfer

Old behaviour: when the connection was already transferring, these functions emitted a warning and returned `false`.

New behaviour: they throw an `Error`. `ftp_close()` already throws on the same condition. In `ext/ftp/php_ftp.c` at the tag the message is `Cannot start a transfer while another transfer is in progress` (https://github.com/php/php-src/blob/php-8.6.0/ext/ftp/php_ftp.c#L658).

Affected: code that starts a second non-blocking transfer on a connection before the first one finished and checks for a `false` return value.

No example: the behaviour needs an FTP server.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L55-L58

## GD

### imagesetstyle(), imagefilter() and imagecrop() array argument validation

Old behaviour: `UPGRADING` does not describe the previous handling of wrongly typed or out-of-range array entries.

New behaviour: `imagesetstyle()`, `imagefilter()` and `imagecrop()` filter the types and values of their array arguments and raise a `TypeError` or `ValueError` accordingly.

Affected: calls that pass arrays containing non-integer entries or integers outside the C `int` range: the `$style` array of `imagesetstyle()`, the colour array of `imagefilter()` (shown with `IMG_FILTER_SCATTER`), and the `$rectangle` array of `imagecrop()`.

```php
<?php
$im = imagecreatetruecolor(10, 10);

$calls = [
    'imagesetstyle type'  => fn() => imagesetstyle($im, [0xFF0000, 'red']),
    'imagesetstyle value' => fn() => imagesetstyle($im, [PHP_INT_MAX]),
    'imagefilter type'    => fn() => imagefilter($im, IMG_FILTER_SCATTER, 0, 1, ['red']),
    'imagefilter value'   => fn() => imagefilter($im, IMG_FILTER_SCATTER, 0, 1, [PHP_INT_MAX]),
    'imagecrop type'      => fn() => imagecrop($im, ['x' => 0, 'y' => 0, 'width' => 'wide', 'height' => 5]),
    'imagecrop value'     => fn() => imagecrop($im, ['x' => 0, 'y' => 0, 'width' => PHP_INT_MAX, 'height' => 5]),
];

foreach ($calls as $name => $call) {
    try {
        $call();
        echo "$name: no error\n";
    } catch (Throwable $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
TypeError: imagesetstyle(): Argument #2 ($style) must only have elements of type int, string given
ValueError: imagesetstyle(): Argument #2 ($style) elements must be between -2147483648 and 2147483647
TypeError: imagefilter(): Argument #5 must be of type int, string given
ValueError: imagefilter(): Argument #5 value must be between 0 and 2147483647
TypeError: imagecrop(): Argument #2 ($rectangle) "width" key must be of type int, string given
ValueError: imagecrop(): Argument #2 ($rectangle) "width" key must be between -2147483648 and 2147483647
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L61-L62

### imageaffinematrixget() $options type

Old behaviour: `UPGRADING` does not describe the previous handling of other argument types.

New behaviour: `imageaffinematrixget()` enforces the documented `array|float` type for the `$options` parameter, including the corresponding weak and strict typing behaviour.

Affected: calls that pass a value that is neither an array nor convertible to `float`, and, under `declare(strict_types=1)`, calls that pass a numeric string.

```php
<?php
try {
    imageaffinematrixget(IMG_AFFINE_ROTATE, 'ninety');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

// In weak mode a numeric string is converted to float.
var_dump(count(imageaffinematrixget(IMG_AFFINE_ROTATE, '90')));
```

Output on PHP 8.6.0:

```text
TypeError: imageaffinematrixget(): Argument #2 ($options) must be of type array|float, string given
int(6)
```

With strict typing the numeric string is rejected as well:

```php
<?php
declare(strict_types=1);

try {
    imageaffinematrixget(IMG_AFFINE_ROTATE, '90');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
TypeError: imageaffinematrixget(): Argument #2 ($options) must be of type array|float, string given
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L63-L65

## GMP

### gmp_fact() argument range

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `gmp_fact()` throws a `ValueError` if `$num` does not fit into an unsigned long.

Affected: calls with a `GMP` object or numeric string larger than the platform's unsigned long.

```php
<?php
try {
    gmp_fact(gmp_init('18446744073709551616')); // 2 ** 64
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: gmp_fact(): Argument #1 ($num) must be between 0 and 18446744073709551615
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L68-L69

### gmp_pow(), gmp_binomial(), gmp_root() and gmp_rootrem() second argument range

Old behaviour: the four negative arguments used in the example were already rejected with `ValueError` in PHP 8.5.13 ([gmp.c L1106-L1146](https://github.com/php/php-src/blob/php-8.5.13/ext/gmp/gmp.c#L1106-L1146), [L1219-L1280](https://github.com/php/php-src/blob/php-8.5.13/ext/gmp/gmp.c#L1219-L1280)).

New behaviour: `gmp_pow()`, `gmp_binomial()`, `gmp_root()` and `gmp_rootrem()` now reject a second argument above the range of a C `unsigned long` instead of truncating it ([gmp.c L1157-L1197](https://github.com/php/php-src/blob/php-8.6.0/ext/gmp/gmp.c#L1157-L1197), [L1303-L1364](https://github.com/php/php-src/blob/php-8.6.0/ext/gmp/gmp.c#L1303-L1364)). This upper bound can only be exceeded on platforms where a PHP `int` is wider than a C `unsigned long`. The example below shows the PHP 8.6.0 range messages, rather than newly rejected negative inputs.

Affected: calls whose second argument (`$exponent`, `$k`, `$nth`) is outside the range reported in the message.

```php
<?php
$calls = [
    fn() => gmp_pow(2, -1),
    fn() => gmp_binomial(10, -1),
    fn() => gmp_root(8, -3),
    fn() => gmp_rootrem(8, -3),
];

foreach ($calls as $call) {
    try {
        $call();
    } catch (ValueError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
ValueError: gmp_pow(): Argument #2 ($exponent) must be between 0 and 18446744073709551615
ValueError: gmp_binomial(): Argument #2 ($k) must be between 0 and 18446744073709551615
ValueError: gmp_root(): Argument #2 ($nth) must be between 1 and 18446744073709551615
ValueError: gmp_rootrem(): Argument #2 ($nth) must be between 1 and 18446744073709551615
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L70-L71

### GMP shift and exponentiation operators with a GMP right operand out of range

Old behaviour: a `GMP` right operand outside the unsigned long range was silently truncated.

New behaviour: the shift (`<<`, `>>`) and exponentiation (`**`) operators on `GMP` objects throw a `ValueError` when the `GMP` right operand is outside the unsigned long range.

Affected: arithmetic on `GMP` objects where the shift width or exponent is itself a large `GMP` value.

```php
<?php
$one = gmp_init(1);
$tooLarge = gmp_init('18446744073709551616'); // 2 ** 64

foreach ([
    '<<' => fn() => $one << $tooLarge,
    '>>' => fn() => $one >> $tooLarge,
    '**' => fn() => $one ** $tooLarge,
] as $operator => $operation) {
    try {
        $operation();
    } catch (ValueError $e) {
        echo $operator, ' ', get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
<< ValueError: Shift must be between 0 and 18446744073709551615
>> ValueError: Shift must be between 0 and 18446744073709551615
** ValueError: Exponent must be between 0 and 18446744073709551615
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L72-L74

### GMP integer strings containing NUL bytes

Old behaviour: strings containing NUL bytes were silently truncated.

New behaviour: GMP integer string parsing throws a `ValueError` for strings containing NUL bytes.

Affected: any GMP function that receives a number as a string from untrusted or binary input.

```php
<?php
try {
    gmp_init("12\x0034");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    gmp_add("12\x0034", 1);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: gmp_init(): Argument #1 ($num) is not an integer string
ValueError: gmp_add(): Argument #1 ($num1) is not an integer string
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L75-L76

### gmp_powm() modulo by zero

Old behaviour: `UPGRADING` does not quote the previous message.

New behaviour: `gmp_powm()` with a zero modulus raises a `DivisionByZeroError` whose message includes the function name and the argument index (`$modulus`).

Affected: code or tests that compare the exact exception message.

```php
<?php
try {
    gmp_powm(2, 3, 0);
} catch (DivisionByZeroError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
DivisionByZeroError: gmp_powm(): Argument #3 ($modulus) Modulo by zero
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L77-L78

## Intl

### Non-stringable object passed as an Intl time zone

Old behaviour: passing a non-stringable object as a time zone raised an `Error`.

New behaviour: passing a non-stringable object as a time zone to Intl APIs that accept time zone objects or strings raises a `TypeError`.

Affected: tests or code that assert the exact exception class. The thrown `TypeError` is still an instance of `Error` (second line of the output), so `catch (Error $e)` keeps matching.

```php
<?php
try {
    IntlCalendar::createInstance(new stdClass);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
    var_dump($e instanceof Error);
}

try {
    new IntlDateFormatter('en_US', IntlDateFormatter::SHORT, IntlDateFormatter::SHORT, new stdClass);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
TypeError: IntlCalendar::createInstance(): Argument #1 ($timezone) Object of class stdClass could not be converted to string
bool(true)
TypeError: IntlDateFormatter::__construct(): Argument #4 ($timezone) Object of class stdClass could not be converted to string
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L81-L82

### IntlIterator::current() outside a valid position

Old behaviour: calling `IntlIterator::current()` before the iterator was positioned, or after it became invalid, exposed an undefined value.

New behaviour: it returns `null` in both situations.

Affected: code that calls `current()` on an `IntlIterator` without `rewind()` or after the end of the iteration.

```php
<?php
$iterator = IntlTimeZone::createEnumeration('US');

var_dump($iterator->current());       // before the iterator is positioned

$iterator->rewind();
var_dump(is_string($iterator->current()));

foreach ($iterator as $zone) {
}
var_dump($iterator->valid());
var_dump($iterator->current());       // after the iterator became invalid
```

Output on PHP 8.6.0:

```text
NULL
bool(true)
bool(false)
NULL
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L83-L85

### IntlBreakIterator::getLocale() with an invalid type

Old behaviour: `IntlBreakIterator::getLocale()` returned `false` when the type was neither `Locale::ACTUAL_LOCALE` nor `Locale::VALID_LOCALE`.

New behaviour: it raises a `ValueError`.

Affected: code that passes another integer and checks for `false`.

```php
<?php
$iterator = IntlBreakIterator::createWordInstance('en_US');

var_dump($iterator->getLocale(Locale::VALID_LOCALE));

try {
    $iterator->getLocale(99);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
string(5) "en_US"
ValueError: IntlBreakIterator::getLocale(): Argument #1 ($type) must be either Locale::ACTUAL_LOCALE or Locale::VALID_LOCALE
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L86-L88

### MessageFormatter::parse() and parseMessage() with PHP_INT_MIN

Old behaviour: on 64-bit platforms, parsing the integer value `PHP_INT_MIN` returned it as `float`.

New behaviour: `MessageFormatter::parse()` and `MessageFormatter::parseMessage()` return `PHP_INT_MIN` as `int` on 64-bit platforms.

Affected: code that type-checks parsed numbers at the lower integer boundary.

```php
<?php
$formatter = new MessageFormatter('en_US', '{0,number,integer}');

var_dump($formatter->parse('-9,223,372,036,854,775,808'));
var_dump(MessageFormatter::parseMessage('en_US', '{0,number,integer}', '-9,223,372,036,854,775,808'));
var_dump(PHP_INT_MIN);
```

Output on PHP 8.6.0:

```text
array(1) {
  [0]=>
  int(-9223372036854775808)
}
array(1) {
  [0]=>
  int(-9223372036854775808)
}
int(-9223372036854775808)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L89-L90

### IntlBreakIterator::getPartsIterator() $type parameter type

Old behaviour: the `$type` parameter of `IntlBreakIterator::getPartsIterator()` was declared as `string`.

New behaviour: it is declared as `int`, matching the underlying implementation.

Affected: code that reads the parameter type by reflection, and stubs used by static analysis. Argument parsing is unchanged; the implementation already read `$type` as an int.

```php
<?php
declare(strict_types=1);

$iterator = IntlBreakIterator::createWordInstance('en_US');
$iterator->setText('one two');

echo (new ReflectionMethod(IntlBreakIterator::class, 'getPartsIterator'))->getParameters()[0], "\n";

foreach ($iterator->getPartsIterator(IntlPartsIterator::KEY_RIGHT) as $key => $part) {
    echo $key, ' => ', var_export($part, true), "\n";
}

try {
    $iterator->getPartsIterator('1');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Parameter #0 [ <optional> int $type = IntlPartsIterator::KEY_SEQUENTIAL ]
3 => 'one'
4 => ' '
7 => 'two'
TypeError: IntlBreakIterator::getPartsIterator(): Argument #1 ($type) must be of type int, string given
```

Output of the same script on PHP 8.5.13:

```text
Parameter #0 [ <optional> string $type = IntlPartsIterator::KEY_SEQUENTIAL ]
3 => 'one'
4 => ' '
7 => 'two'
TypeError: IntlBreakIterator::getPartsIterator(): Argument #1 ($type) must be of type int, string given
```

The `TypeError` in the last line comes from argument parsing under `strict_types`, and argument parsing is unchanged: PHP 8.5.13 throws the same `TypeError`, and the method reads `$type` with `Z_PARAM_LONG` at the tag `php-8.5.13` (https://github.com/php/php-src/blob/php-8.5.13/ext/intl/breakiterator/breakiterator_methods.cpp#L322-L324) and at the tag `php-8.6.0` (https://github.com/php/php-src/blob/php-8.6.0/ext/intl/breakiterator/breakiterator_methods.cpp#L320-L322). Only the type declared in the stub changed.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L91-L92

### UConverter::transcode() from_subst and to_subst length

Old behaviour: `from_subst` and `to_subst` option values longer than 127 bytes had their length silently truncated before being passed to ICU.

New behaviour: `UConverter::transcode()` rejects `from_subst` and `to_subst` option values longer than 127 bytes. With `intl.use_exceptions` disabled, the call returns `false` and sets `U_ILLEGAL_ARGUMENT_ERROR`; with it enabled, the call throws `IntlException`.

Affected: calls that pass very long substitution strings.

The example passes a 1-byte and a 257-byte `to_subst`. At the tag `php-8.5.13` the length is masked with `0x7F` before it is passed to ICU (https://github.com/php/php-src/blob/php-8.5.13/ext/intl/converter/converter.c#L763-L774), which turns 257 into 1. At the tag `php-8.6.0` a length above 127 sets the error before ICU is called (https://github.com/php/php-src/blob/php-8.6.0/ext/intl/converter/converter.cpp#L689-L696).

```php
<?php
ini_set('intl.use_exceptions', '0');
$text = "a\u{20AC}b"; // the euro sign cannot be converted to Latin-1

// A 1-byte substitution string replaces the character.
var_dump(UConverter::transcode($text, 'latin1', 'utf-8', ['to_subst' => '?']));

// PHP 8.6 rejects a substitution string longer than 127 bytes.
var_dump(UConverter::transcode($text, 'latin1', 'utf-8', ['to_subst' => str_repeat('?', 257)]));
var_dump(intl_get_error_message());

// With exceptions enabled, PHP 8.6 throws instead of returning false.
ini_set('intl.use_exceptions', '1');
try {
    var_dump(UConverter::transcode($text, 'latin1', 'utf-8', ['to_subst' => str_repeat('?', 257)]));
} catch (IntlException $e) {
    echo $e::class, ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
string(3) "a?b"
bool(false)
string(93) "UConverter::transcode(): returned error 1: U_ILLEGAL_ARGUMENT_ERROR: U_ILLEGAL_ARGUMENT_ERROR"
IntlException: UConverter::transcode(): returned error 1: U_ILLEGAL_ARGUMENT_ERROR
```

Output of the same script on PHP 8.5.13:

```text
string(3) "a?b"
string(3) "a?b"
string(12) "U_ZERO_ERROR"
string(3) "a?b"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L93-L95

### ResourceBundle::get() and resourcebundle_get() fallback error message

Old behaviour: a lookup with fallback disabled was reported with the malformed text `without fallback from to <locale>`.

New behaviour: `ResourceBundle::get()` and `resourcebundle_get()` report fallback-disabled resource lookups with `without fallback to <locale>`.

Affected: code or tests that match this error message text.

```php
<?php
$bundle = new ResourceBundle('de_DE', null);

var_dump($bundle->get('NumberElements', false));
var_dump($bundle->getErrorMessage());

var_dump(resourcebundle_get($bundle, 'NumberElements', false));
var_dump(intl_get_error_message());
```

Output on PHP 8.6.0:

```text
NULL
string(111) "ResourceBundle::get(): Cannot load element 'NumberElements' without fallback to de_DE: U_USING_FALLBACK_WARNING"
NULL
string(110) "resourcebundle_get(): Cannot load element 'NumberElements' without fallback to de_DE: U_USING_FALLBACK_WARNING"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L96-L98

### IntlDateFormatter::parse() and IntlDateFormatter::localtime() offset argument type

Old behaviour: an offset argument that was not an `int` was silently converted.

New behaviour: `IntlDateFormatter::parse()` / `datefmt_parse()` and `IntlDateFormatter::localtime()` / `datefmt_localtime()` raise a `TypeError` when the offset argument is not of type `int`.

Affected: callers whose offset variable holds a value that cannot be read as an int, such as a non-numeric string. On PHP 8.6.0 an unset or `null` variable, an integral float and a numeric string are still accepted.

Adaptation: initialize the offset variable with an `int`, as in the last two lines of the example.

```php
<?php
$formatter = new IntlDateFormatter('en_US', IntlDateFormatter::SHORT, IntlDateFormatter::NONE, 'UTC');

$offset = 'abc';
try {
    $formatter->parse('1/1/20', $offset);
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    $formatter->localtime('1/1/20', $offset);
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

$offset = 0;
var_dump($formatter->parse('1/1/20', $offset));
var_dump($offset);
```

Output on PHP 8.6.0:

```text
TypeError: IntlDateFormatter::parse(): Argument #2 ($offset) must be of type int, string given
TypeError: IntlDateFormatter::localtime(): Argument #2 ($offset) must be of type int, string given
int(1577836800)
int(6)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L99-L102

### Collator::sort() and Collator::asort() conversion failures

Old behaviour: when a value could not be converted between UTF-8 and UTF-16 during comparison, `Collator::sort()`, `collator_sort()`, `Collator::asort()` and `collator_asort()` emitted a warning and compared the value as an empty string.

New behaviour: these failures are reported through the intl error mechanism and the function returns `false`. With `intl.use_exceptions` enabled, they throw `IntlException`.

Affected: code that sorts strings which may contain invalid UTF-8 and does not check the return value.

```php
<?php
$collator = new Collator('en_US');

$values = ['b', "\xFF", 'a'];
var_dump($collator->sort($values));
var_dump($collator->getErrorMessage());

$values = ['b', "\xFF", 'a'];
var_dump(collator_asort($collator, $values));
var_dump(intl_get_error_message());

ini_set('intl.use_exceptions', '1');
try {
    $values = ['b', "\xFF", 'a'];
    $collator->sort($values);
} catch (IntlException $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
bool(false)
string(82) "Collator::sort(): Error converting hash from UTF-8 to UTF-16: U_INVALID_CHAR_FOUND"
bool(false)
string(82) "collator_asort(): Error converting hash from UTF-8 to UTF-16: U_INVALID_CHAR_FOUND"
IntlException: Collator::sort(): Error converting hash from UTF-8 to UTF-16
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L103-L107

## MBstring

### mbstring Unicode data tables updated to Unicode 18.0

New behaviour: the Unicode data tables of mbstring have been updated to Unicode 18.0. `UPGRADING` lists this under backward incompatible changes and gives no further detail.

Affected: `UPGRADING` states nothing more specific.

No example: `UPGRADING` names no function or character whose result changed.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L110-L110

## PCNTL

### pcntl_alarm() seconds range

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `pcntl_alarm()` raises a `ValueError` if the seconds argument is lower than zero or greater than the platform's `UINT_MAX`.

Affected: calls with a negative or very large number of seconds.

```php
<?php
foreach ([-1, PHP_INT_MAX] as $seconds) {
    try {
        pcntl_alarm($seconds);
    } catch (ValueError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
ValueError: pcntl_alarm(): Argument #1 ($seconds) must be between 0 and 4294967295
ValueError: pcntl_alarm(): Argument #1 ($seconds) must be between 0 and 4294967295
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L113-L114

### pcntl_exec() $args must be a list

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `pcntl_exec()` raises a `ValueError` if the `$args` argument is not a list array.

Affected: calls that pass an associative array, or an array with gaps in its integer keys, as `$args`.

```php
<?php
try {
    pcntl_exec('/bin/true', ['first' => 'a', 'second' => 'b']);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: pcntl_exec(): Argument #2 ($args) must be a list array
```

Adaptation: pass a list, for example the result of `array_values()`.

```php
<?php
$args = ['first' => 'a', 'second' => 'b'];

// The process is replaced by /bin/echo, which prints its arguments.
pcntl_exec('/bin/echo', array_values($args));
```

Output on PHP 8.6.0:

```text
a b
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L115-L116

## PCRE

### preg_grep() return value on a PCRE execution error

Old behaviour: when a PCRE execution error occurred (for example malformed UTF-8 input with the `/u` modifier), `preg_grep()` returned a partial array.

New behaviour: `preg_grep()` returns `false`, consistent with the other `preg_*` functions.

Affected: code that uses the result of `preg_grep()` as an array without checking for `false`, for example in `foreach` or `count()`.

Adaptation: check for `false` and read `preg_last_error()` / `preg_last_error_msg()`.

```php
<?php
$result = preg_grep('/a/u', ['abc', "a\xFF", 'bar']);
var_dump($result);
var_dump(preg_last_error_msg());
```

Output on PHP 8.6.0:

```text
bool(false)
string(56) "Malformed UTF-8 characters, possibly incorrectly encoded"
```

Output of the same script on PHP 8.5.13:

```text
array(1) {
  [0]=>
  string(3) "abc"
}
string(56) "Malformed UTF-8 characters, possibly incorrectly encoded"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L119-L121

## PGSQL

### pg_fetch_object() constructor argument and class errors

Old behaviour: the `ValueError` for a non-empty `$constructor_args` on a class without a constructor was reported on the `$class` argument.

New behaviour: `pg_fetch_object()` reports that `ValueError` on the `$constructor_args` argument. Errors raised when the requested class is not instantiable (abstract class, interface, enum) now surface before the row is fetched.

Affected: code or tests that match the argument named in the error message, and code that relied on a row being consumed before the class error was raised.

No example: the function needs a PostgreSQL server.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L124-L128

## Phar

### Phar::mungServer() with an invalid value

Old behaviour: an invalid value in the array passed to `Phar::mungServer()` was silently ignored.

New behaviour: an invalid value now raises an exception.

> Note: `UPGRADING` says that a `ValueError` is raised. PHP 8.6.0 throws a `PharException` (see the output below, and `ext/phar/phar_object.c` at the tag: https://github.com/php/php-src/blob/php-8.6.0/ext/phar/phar_object.c#L886-L905). `PharException` is not a `ValueError`. The `NEWS` file of the tag says only "Invalid values now throw in Phar::mungServer() instead of being silently ignored".

Affected: calls that pass anything other than `PHP_SELF`, `REQUEST_URI`, `SCRIPT_FILENAME` or `SCRIPT_NAME`.

```php
<?php
try {
    Phar::mungServer(['REQUEST_URI', 'NOT_A_SERVER_KEY']);
    echo "no error\n";
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
    var_dump($e instanceof ValueError);
}
```

Output on PHP 8.6.0:

```text
PharException: Invalid value passed to Phar::mungServer(), expecting an array of any of these strings: PHP_SELF, REQUEST_URI, SCRIPT_FILENAME, SCRIPT_NAME
bool(false)
```

Output of the same script on PHP 8.5.13:

```text
no error
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L131-L132

### Phar::addEmptyDir() and the magic .phar directory

Old behaviour: `Phar::addEmptyDir()` rejected `.phar` paths.

New behaviour: it also rejects `/.phar` paths, and raises the same `BadMethodCallException` for attempts to create the reserved magic `.phar` directory through that form.

Affected: code that creates directories under a leading-slash `/.phar` path inside an archive, when upgrading from PHP 8.5.7 or earlier.

The same fix is part of PHP 8.5.8 and later, which is why PHP 8.5.13 prints the same output; only code coming from PHP 8.5.7 or earlier sees a change (https://github.com/php/php-src/blob/php-8.5.13/NEWS#L1110-L1112).

```php
<?php
// PharData is used so that the script runs with the default phar.readonly=1.
$path = sys_get_temp_dir() . '/example-' . bin2hex(random_bytes(4)) . '.tar';
$archive = new PharData($path);

foreach (['.phar', '/.phar', '/.phar/nested'] as $directory) {
    try {
        $archive->addEmptyDir($directory);
        echo var_export($directory, true), ": added\n";
    } catch (BadMethodCallException $e) {
        echo var_export($directory, true), ': ', get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
'.phar': BadMethodCallException: Cannot create a directory in magic ".phar" directory
'/.phar': BadMethodCallException: Cannot create a directory in magic ".phar" directory
'/.phar/nested': BadMethodCallException: Cannot create a directory in magic ".phar" directory
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L133-L135

### Phar::addEmptyDir() with names that only share the .phar prefix

Old behaviour: `UPGRADING` does not describe it. The `NEWS` file of the tag words the change as "Phar::addEmptyDir() now allows non-magic directory names that merely share the ".phar" prefix".

New behaviour: `Phar::addEmptyDir()` treats non-magic names that merely share the `.phar` prefix as ordinary directories.

Affected: code that expected an exception for directory names such as `.pharmacy`, when upgrading from PHP 8.5.7 or earlier.

The same fix is part of PHP 8.5.8 and later, which is why PHP 8.5.13 prints the same output; only code coming from PHP 8.5.7 or earlier sees a change (https://github.com/php/php-src/blob/php-8.5.13/NEWS#L1110-L1112).

```php
<?php
// PharData is used so that the script runs with the default phar.readonly=1.
$path = sys_get_temp_dir() . '/example-' . bin2hex(random_bytes(4)) . '.tar';
$archive = new PharData($path);

$archive->addEmptyDir('.pharmacy');
$archive->addEmptyDir('.phar-data');

var_dump($archive['.pharmacy']->isDir());
var_dump($archive['.phar-data']->isDir());

unset($archive);
unlink($path);
```

Output on PHP 8.6.0:

```text
bool(true)
bool(true)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L136-L137

### Automatic Phar detection when including files

Old behaviour: an included file could be interpreted as a Phar archive when `.phar` occurred in a directory name of its path, or as part of an extension such as `.pharma`.

New behaviour: files are only automatically interpreted as Phar archives when included if `.phar` occurs as an extension in the filename component of their paths.

Affected: applications that include Phar archives stored under a name without a `.phar` extension in the filename itself, for example an archive placed inside a directory called `something.phar/`. Such an include now compiles the bytes of the archive as PHP source; with the tar-based archive of the example below the result is a `ParseError`.

Adaptation: `UPGRADING` names none. The stated rule is that the filename component must carry `.phar` as an extension.

The example builds a Phar archive, which the default `phar.readonly=1` setting prevents.

Run with `-d phar.readonly=0`:
```php
<?php
$dir = sys_get_temp_dir() . '/phar-include-example';
mkdir($dir . '/dir.phar', recursive: true);

// A tar-based Phar archive with one packaged PHP file and a stub that prints
// a line when the archive itself is included.
$phar = new Phar($dir . '/app.phar.tar');
$phar['index.php'] = '<?php return "packaged file";';
$phar->setStub('<?php echo "included as a Phar archive\n"; __HALT_COMPILER();');
unset($phar);

// The same archive under two names in which ".phar" is not an extension of the filename.
copy($dir . '/app.phar.tar', $dir . '/dir.phar/app.tar');
copy($dir . '/app.phar.tar', $dir . '/app.pharma');

foreach (['app.phar.tar', 'dir.phar/app.tar', 'app.pharma'] as $name) {
    echo $name, ': ';
    try {
        include $dir . '/' . $name;
    } catch (ParseError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}

array_map(unlink(...), [$dir . '/app.phar.tar', $dir . '/dir.phar/app.tar', $dir . '/app.pharma']);
rmdir($dir . '/dir.phar');
rmdir($dir);
```

Output on PHP 8.6.0:

```text
app.phar.tar: included as a Phar archive
dir.phar/app.tar: ParseError: syntax error, unexpected character 0x00, expecting end of file
app.pharma: ParseError: syntax error, unexpected character 0x00, expecting end of file
```

Output of the same script on PHP 8.5.13:

```text
app.phar.tar: included as a Phar archive
dir.phar/app.tar: included as a Phar archive
app.pharma: included as a Phar archive
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L138-L141

## Session

### NUL bytes in session.cookie_path, session.cookie_domain and session.cache_limiter

Old behaviour: NUL bytes were silently accepted. For `session.cookie_path` and `session.cookie_domain` this caused the SAPI to drop the `Set-Cookie` header; for `session.cache_limiter` the value was silently truncated at the NUL byte.

New behaviour: setting `session.cookie_path`, `session.cookie_domain` or `session.cache_limiter` to a value containing NUL bytes emits a warning and leaves the setting unchanged.

Affected: code that builds these settings from request data or other unvalidated input.

```php
<?php
ob_start(); // keep the warnings from sending headers, which would lock the session settings

var_dump(ini_set('session.cookie_path', "/app\0/hidden"));
var_dump(ini_get('session.cookie_path'));

var_dump(ini_set('session.cookie_domain', "example.com\0.other.test"));
var_dump(ini_get('session.cookie_domain'));

var_dump(ini_set('session.cache_limiter', "public\0x"));
var_dump(ini_get('session.cache_limiter'));
```

Output on PHP 8.6.0:

```text
Warning: ini_set(): "session.cookie_path" must not contain null bytes in Standard input code on line 4
bool(false)
string(1) "/"

Warning: ini_set(): "session.cookie_domain" must not contain null bytes in Standard input code on line 7
bool(false)
string(0) ""

Warning: ini_set(): "session.cache_limiter" must not contain null bytes in Standard input code on line 10
bool(false)
string(7) "nocache"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L144-L148

### session_module_name() with NUL bytes

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: a `ValueError` is thrown if `$name` is a string containing NUL bytes in `session_module_name()`. `UPGRADING` calls the parameter `$name`; the message of PHP 8.6.0 names it `$module`.

Affected: code that passes an unvalidated handler name.

```php
<?php
try {
    session_module_name("files\0x");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: session_module_name(): Argument #1 ($module) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L149-L150

### session_encode() return value for an empty session

Old behaviour: `session_encode()` returned `false` for an empty session.

New behaviour: `session_encode()` returns an empty string for empty sessions. It returns `false` only when the session data could not be encoded. This mainly happens with the default serialization handler if a key contains the pipe character `|`.

Affected: code that tests `session_encode() === false` to detect an empty session.

Adaptation: test for `''` to detect an empty session, and treat `false` as an encoding failure.

```php
<?php
session_start();
var_dump(session_encode());

$_SESSION['a|b'] = 1;
var_dump(session_encode());
unset($_SESSION['a|b']);
```

Output on PHP 8.6.0:

```text
string(0) ""

Warning: session_encode(): Failed to write session data. Data contains invalid key "a|b" in Standard input code on line 6
bool(false)
```

Output of the same script on PHP 8.5.13:

```text
bool(false)

Warning: session_encode(): Failed to write session data. Data contains invalid key "a|b" in Standard input code on line 6
bool(false)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L151-L154

### session.lazy_write and empty sessions: updateTimestamp() instead of write()

Old behaviour: `write()` was always called for empty sessions, because `session_encode()` returned `false` and the `session.lazy_write` comparison was bypassed.

New behaviour: when `session.lazy_write` is enabled and a session handler implements `SessionUpdateTimestampHandlerInterface`, sessions that were read as empty and remain empty at write time trigger `updateTimestamp()` instead of `write()`.

Affected: custom session handlers that rely on `write()` being called with empty data, for example to destroy the session.

```php
<?php
class LoggingHandler implements
    SessionHandlerInterface,
    SessionIdInterface,
    SessionUpdateTimestampHandlerInterface
{
    public array $log = [];

    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function destroy(string $id): bool { return true; }
    public function gc(int $max_lifetime): int|false { return 0; }
    public function create_sid(): string { return bin2hex(random_bytes(16)); }
    public function validateId(string $id): bool { return true; }

    public function write(string $id, string $data): bool
    {
        $this->log[] = 'write(' . var_export($data, true) . ')';
        return true;
    }

    public function updateTimestamp(string $id, string $data): bool
    {
        $this->log[] = 'updateTimestamp(' . var_export($data, true) . ')';
        return true;
    }
}

$handler = new LoggingHandler();
session_set_save_handler($handler);
session_start();            // read() returns an empty session
session_write_close();      // the session is still empty

var_dump(ini_get('session.lazy_write'));
print_r($handler->log);
```

Output on PHP 8.6.0:

```text
string(1) "1"
Array
(
    [0] => updateTimestamp('')
)
```

Output of the same script on PHP 8.5.13:

```text
string(1) "1"
Array
(
    [0] => write('')
)
```

Adaptation, from `UPGRADING`: implement the same logic in the handler's `updateTimestamp()` method.

```php
<?php
class Handler implements
    SessionHandlerInterface,
    SessionIdInterface,
    SessionUpdateTimestampHandlerInterface
{
    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function gc(int $max_lifetime): int|false { return 0; }
    public function create_sid(): string { return bin2hex(random_bytes(16)); }
    public function validateId(string $id): bool { return true; }

    public function destroy(string $id): bool
    {
        echo "destroy()\n";
        return true;
    }

    public function write(string $id, string $data): bool
    {
        return $data === '' ? $this->destroy($id) : true;
    }

    public function updateTimestamp(string $id, string $data): bool
    {
        // Same empty-data handling as write(), as UPGRADING advises.
        return $data === '' ? $this->destroy($id) : true;
    }
}

session_set_save_handler(new Handler());
session_start();
session_write_close();
```

Output on PHP 8.6.0:

```text
destroy()
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L155-L162

### session.use_strict_mode, session.cookie_httponly and session.cookie_samesite defaults

The defaults of three session INI settings changed to provide secure behaviour out of the box:

| INI setting | Default before 8.6 | Default in 8.6 |
| --- | --- | --- |
| `session.use_strict_mode` | `0` | `1` |
| `session.cookie_httponly` | `0` | `1` |
| `session.cookie_samesite` | not set | `Lax` |

- `session.use_strict_mode=1`: strict mode rejects uninitialized session IDs, mitigating session fixation. Affected: custom session handlers that relied on accepting externally supplied IDs without a corresponding storage entry. They must either implement `validateId()` / `create_sid()` or explicitly set the option to `0`.
- `session.cookie_httponly=1`: session cookies are no longer accessible to JavaScript via `document.cookie`. Affected: applications that read the session cookie from JavaScript. They must explicitly set the option to `0`.
- `session.cookie_samesite="Lax"`: session cookies are no longer sent on cross-site requests other than top-level navigations using safe HTTP methods. Affected: applications that depend on session cookies being sent on cross-site POST submissions. They must explicitly set the option to `"None"` and also set `session.cookie_secure` to `1`.

The RFC adds that with the files save handler an externally supplied ID is rejected because no matching session file exists at the time of the first request, and that the session should be written and closed on the originating side (`session_write_close()`) before the ID is presented to the receiving side.

```php
<?php
var_dump(ini_get('session.use_strict_mode'));
var_dump(ini_get('session.cookie_httponly'));
var_dump(ini_get('session.cookie_samesite'));
```

Output on PHP 8.6.0:

```text
string(1) "1"
string(1) "1"
string(3) "Lax"
```

Output of the same script on PHP 8.5.13:

```text
string(1) "0"
string(1) "0"
string(0) ""
```

Effect of strict mode on a session ID that is supplied before any session data exists for it:

```php
<?php
ob_start(); // nothing may be sent before session_start()

session_id('chosenbytheclient00000000');
session_start();

// true when PHP kept the supplied, uninitialized session ID
var_dump(session_id() === 'chosenbytheclient00000000');
session_destroy();
```

Output on PHP 8.6.0:

```text
bool(false)
```

Output of the same script on PHP 8.5.13:

```text
bool(true)
```

Restoring the previous values explicitly:

```php
<?php
ob_start(); // nothing may be sent before session_start()

ini_set('session.use_strict_mode', '0');
ini_set('session.cookie_httponly', '0');
ini_set('session.cookie_samesite', '');

session_id('chosenbytheclient00000000');
session_start();

var_dump(session_id() === 'chosenbytheclient00000000');
var_dump(session_get_cookie_params()['httponly']);
var_dump(session_get_cookie_params()['samesite']);
session_destroy();
```

Output on PHP 8.6.0:

```text
bool(true)
bool(false)
string(0) ""
```

Sending the session cookie on cross-site POST requests, as `UPGRADING` describes (`None` together with `session.cookie_secure=1`):

```php
<?php
ob_start(); // nothing may be sent before session_start()

ini_set('session.cookie_samesite', 'None');
ini_set('session.cookie_secure', '1');

session_start();

var_dump(session_get_cookie_params()['samesite']);
var_dump(session_get_cookie_params()['secure']);
session_destroy();
```

Output on PHP 8.6.0:

```text
string(4) "None"
bool(true)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180 | RFC: https://wiki.php.net/rfc/session_security_defaults

### SessionHandler::validateId()

New behaviour: `SessionHandler::validateId()` has been added and delegates to the configured save handler.

Affected:

- A subclass of `SessionHandler` that declares `validateId()` without a return type now emits a deprecation notice for the tentative `bool` return type.
- A subclass that overrides `open()` without calling `parent::open()` keeps its previous behaviour and emits a warning when an ID is validated.

A subclass that declares `validateId()` without a return type; the reflection dump shows the new method and its tentative return type:

```php
<?php
class LegacyHandler extends SessionHandler
{
    public function validateId($id)
    {
        return true;
    }
}

echo new ReflectionMethod(SessionHandler::class, 'validateId');
```

Output on PHP 8.6.0:

```text
Deprecated: Return type of LegacyHandler::validateId($id) should either be compatible with SessionHandler::validateId(string $id): bool, or the #[\ReturnTypeWillChange] attribute should be used to temporarily suppress the notice in Standard input code on line 4
Method [ <internal:session> public method validateId ] {

  - Parameters [1] {
    Parameter #0 [ <required> string $id ]
  }
  - Tentative return [ bool ]
}
```

Adaptation: declare the method with the signature shown in the notice, `validateId(string $id): bool`.

```php
<?php
class Handler extends SessionHandler
{
    public function validateId(string $id): bool
    {
        return parent::validateId($id);
    }
}

echo "declared without a notice\n";
```

Output on PHP 8.6.0:

```text
declared without a notice
```

A subclass that overrides `open()` without calling `parent::open()`:

```php
<?php
ob_start(); // keep the warning from sending headers before the session cookie

class NoParentOpen extends SessionHandler
{
    public function open(string $path, string $name): bool { return true; }
    public function close(): bool { return true; }
    public function read(string $id): string|false { return ''; }
    public function write(string $id, string $data): bool { return true; }
}

session_set_save_handler(new NoParentOpen());
session_id('abcdefghijklmnopqrstuv');
session_start();
echo "session started\n";
```

Output on PHP 8.6.0:

```text
Warning: SessionHandler::validateId(): Parent session handler is not open, ignoring ID validation in Standard input code on line 14
session started
```

When the overriding `open()` calls `parent::open()`, the same sequence runs without the warning:

```php
<?php
ob_start(); // nothing may be sent before session_start()

class WithParentOpen extends SessionHandler
{
    public function open(string $path, string $name): bool
    {
        return parent::open($path, $name);
    }
}

session_set_save_handler(new WithParentOpen());
session_id('abcdefghijklmnopqrstuv');
session_start();
echo "session started\n";
session_destroy();
```

Output on PHP 8.6.0:

```text
session started
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L181-L186

## Shmop

### shmop_open() key range

Old behaviour: a `$key` outside the platform's `key_t` range was truncated and passed to the operating system.

New behaviour: `shmop_open()` raises a `ValueError` when the `$key` argument is outside the platform's `key_t` range.

Affected: code that derives keys from large integers, for example hashes.

```php
<?php
try {
    shmop_open(PHP_INT_MAX, 'c', 0644, 100);
    echo "no error\n";
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: shmop_open(): Argument #1 ($key) is out of range
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L189-L191

## SimpleXML

### SimpleXMLElement::__construct() with NUL bytes in $data

Old behaviour: with `$dataIsURL` set, the path was truncated at the first NUL byte. Without it, the string went to libxml, which with default options rejects a NUL on current versions but accepts the truncated document on older ones and under `LIBXML_RECOVER`.

New behaviour: `SimpleXMLElement::__construct()` raises a `ValueError` when the `$data` argument contains NUL bytes, matching `simplexml_load_file()`.

Affected: code that constructs `SimpleXMLElement` from unvalidated strings or paths.

```php
<?php
try {
    new SimpleXMLElement("<root/>\0<ignored/>");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    new SimpleXMLElement("/tmp/missing.xml\0.txt", 0, true);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: SimpleXMLElement::__construct(): Argument #1 ($data) must not contain any null bytes
ValueError: SimpleXMLElement::__construct(): Argument #1 ($data) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L194-L199

## SOAP

### SoapClient and SoapServer classmap option with integer keys

Old behaviour: sparse integer-keyed and mixed-keyed arrays could be accepted for the `classmap` option.

New behaviour: the `classmap` option of `SoapClient` and `SoapServer` rejects arrays containing integer keys. `SoapClient` throws `TypeError` for non-array `classmap` options and `ValueError` for arrays containing integer keys, also when the `exceptions` option is disabled.

Affected: code that builds the class map as a list or with numeric keys.

Adaptation: use string keys only (the message asks for an associative array).

```php
<?php
$options = ['location' => 'http://localhost/soap', 'uri' => 'urn:example', 'exceptions' => false];

foreach ([
    'integer keys' => [0 => 'stdClass'],
    'mixed keys'   => ['Item' => 'stdClass', 5 => 'ArrayObject'],
    'not an array' => 'stdClass',
] as $label => $classmap) {
    try {
        new SoapClient(null, $options + ['classmap' => $classmap]);
        echo "$label: accepted\n";
    } catch (Throwable $e) {
        echo "$label: ", get_class($e), ': ', $e->getMessage(), "\n";
    }
}

try {
    new SoapServer(null, ['uri' => 'urn:example', 'classmap' => [0 => 'stdClass']]);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
integer keys: ValueError: SoapClient::__construct(): Argument #2 ($options) "classmap" option must be an associative array
mixed keys: ValueError: SoapClient::__construct(): Argument #2 ($options) "classmap" option must be an associative array
not an array: TypeError: SoapClient::__construct(): Argument #2 ($options) "classmap" option must be of type array, string given
ValueError: SoapServer::__construct(): Argument #2 ($options) "classmap" option must be an associative array
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L202-L206

### SOAP WSDL and XML Schema integer range checks

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: WSDL/XML Schema parsing rejects out-of-range integer values for occurrence constraints and integer restriction facets. Negative `minOccurs` and `maxOccurs` values are rejected as well.

Affected: services whose WSDL contains such values.

No example: it needs a WSDL document as a fixture.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L207-L209

### SOAP encoding error messages

Old behaviour: SOAP encoding errors used the generic message `Encoding: Violation of encoding rules`.

New behaviour: SOAP encoding errors report the affected type or failing operation in the error message.

Affected: code that compares the exact message. `UPGRADING` states that such code may need to be updated.

No example: it needs a WSDL document as a fixture.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L210-L213

## Sockets

### socket_set_option() with SO_ATTACH_REUSEPORT_CBPF: value type and level

Old behaviour: other value types were coerced.

New behaviour: `socket_set_option()` with `SO_ATTACH_REUSEPORT_CBPF` requires an `int` `$value` and a `$level` of `SOL_SOCKET`. Any other value type throws a `TypeError`, and any other level raises a warning and returns `false`.

Affected: callers that pass the value as a string, or use a level other than `SOL_SOCKET`.

```php
<?php
$socket = socket_create(AF_INET, SOCK_STREAM, SOL_TCP);

try {
    socket_set_option($socket, SOL_SOCKET, SO_ATTACH_REUSEPORT_CBPF, '4');
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

var_dump(socket_set_option($socket, SOL_TCP, SO_ATTACH_REUSEPORT_CBPF, 4));
```

Output on PHP 8.6.0:

```text
TypeError: socket_set_option(): Argument #4 ($value) must be of type int when argument #3 ($option) is SO_ATTACH_REUSEPORT_CBPF, string given

Warning: socket_set_option(): Invalid level in Standard input code on line 10
bool(false)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L216-L219

### socket_set_option() with SO_ATTACH_REUSEPORT_CBPF and a value of 0

Old behaviour: a `$value` of `0` used `SO_DETACH_BPF`, an alias of `SO_DETACH_FILTER`, which left the reuseport program attached.

New behaviour: a `$value` of `0` detaches the reuseport filter through `SO_DETACH_REUSEPORT_BPF`.

Affected: code that passes `0` and relied on the reuseport program staying attached.

No example: which program stays attached to the socket is not observable from a short self-contained script.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L220-L223

## Sodium

### sodium_crypto_pwhash() family: ValueError for out-of-range arguments

Old behaviour: `sodium_crypto_pwhash()`, `sodium_crypto_pwhash_str()`, `sodium_crypto_pwhash_scryptsalsa208sha256()` and `sodium_crypto_pwhash_scryptsalsa208sha256_str()` threw `SodiumException` when an argument was out of range.

New behaviour: they throw `ValueError` when an argument is out of range, such as an opslimit or memlimit below the documented minimum. `SodiumException` is still thrown for internal libsodium failures.

Affected: code that catches `SodiumException` around these calls to handle invalid parameters. The thrown `ValueError` is not an instance of `SodiumException` (the `bool(false)` lines in the PHP 8.6.0 output), so such a `catch` block no longer matches.

```php
<?php
try {
    sodium_crypto_pwhash_str('secret', 0, SODIUM_CRYPTO_PWHASH_MEMLIMIT_INTERACTIVE);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
    var_dump($e instanceof SodiumException);
}

try {
    sodium_crypto_pwhash_str('secret', SODIUM_CRYPTO_PWHASH_OPSLIMIT_INTERACTIVE, 1);
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
    var_dump($e instanceof SodiumException);
}
```

Output on PHP 8.6.0:

```text
ValueError: sodium_crypto_pwhash_str(): Argument #2 ($opslimit) must be greater than 0
bool(false)
ValueError: sodium_crypto_pwhash_str(): Argument #3 ($memlimit) must be greater than or equal to 8192
bool(false)
```

Output of the same script on PHP 8.5.13:

```text
SodiumException: sodium_crypto_pwhash_str(): Argument #2 ($opslimit) must be greater than 0
bool(true)
SodiumException: sodium_crypto_pwhash_str(): Argument #3 ($memlimit) must be greater than or equal to 8192
bool(true)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L226-L232

## SPL

### SplObjectStorage::getHash() must not mutate an SplObjectStorage

Old behaviour: a `getHash()` implementation could modify an `SplObjectStorage` instance.

New behaviour: `SplObjectStorage::getHash()` implementations may no longer mutate any `SplObjectStorage` instance. Attempting to do so throws an `Error`.

Affected: subclasses of `SplObjectStorage` whose `getHash()` attaches to, detaches from or otherwise writes to a storage, including a different storage than the one being hashed for.

```php
<?php
class TrackingStorage extends SplObjectStorage
{
    public static SplObjectStorage $seen;

    public function getHash(object $object): string
    {
        self::$seen[$object] = true; // mutates another SplObjectStorage
        return (string) spl_object_id($object);
    }
}

TrackingStorage::$seen = new SplObjectStorage();
$storage = new TrackingStorage();

try {
    $storage[new stdClass] = 1;
    echo "stored\n";
} catch (Error $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Error: Modification of SplObjectStorage during getHash() is prohibited
```

Output of the same script on PHP 8.5.13:

```text
stored
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L235-L236

### SplFileObject::next() without a prior current() call

Old behaviour: `next()` did not advance the stream when no `current()` call had cached a line, so a following `current()` returned the previous line.

New behaviour: `SplFileObject::next()` advances the stream when no prior `current()` call has cached a line. A subsequent `current()` call returns the new line rather than the previous one.

Affected: code that calls `next()` to skip a line (for example a header) without calling `current()` first.

```php
<?php
$file = new SplTempFileObject();
$file->fwrite("line 0\nline 1\nline 2\n");
$file->rewind();

$file->next();               // no current() call has cached a line yet
var_dump($file->current());
```

Output on PHP 8.6.0:

```text
string(7) "line 1
"
```

Output of the same script on PHP 8.5.13:

```text
string(7) "line 0
"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L237-L239

### SplFileObject::fgets() and current()

Old behaviour: `fgets()` cached the returned line, and a following `current()` returned that same line.

New behaviour: `SplFileObject::fgets()` no longer caches the returned line for subsequent `current()` calls. `current()` re-reads from the current stream position instead of returning the line `fgets()` just returned.

Affected: code that mixes `fgets()` and `current()` on the same `SplFileObject`.

```php
<?php
$file = new SplTempFileObject();
$file->fwrite("line 0\nline 1\nline 2\n");
$file->rewind();

var_dump($file->fgets());
var_dump($file->current());
```

Output on PHP 8.6.0:

```text
string(7) "line 0
"
string(7) "line 1
"
```

Output of the same script on PHP 8.5.13:

```text
string(7) "line 0
"
string(7) "line 0
"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L240-L242

### SplFileObject::next() and seek() past EOF: key() value

Old behaviour: `next()` past EOF incremented `key()` without bound, and `seek()` past EOF returned different `key()` values for `SplFileObject` and `SplTempFileObject`.

New behaviour: `SplFileObject::next()` past EOF no longer increments `key()` without bound. `SplFileObject::seek()` past EOF produces the same `key()` value as `SplTempFileObject`.

Affected: code that uses `key()` after the end of the file, for example as a line count.

```php
<?php
$path = tempnam(sys_get_temp_dir(), 'spl');
file_put_contents($path, "line 0\nline 1\nline 2\n");

$file = new SplFileObject($path);
foreach ($file as $line) {
}
$file->next();
$file->next();
$file->next();
echo 'key() after three extra next() calls: ', $file->key(), "\n";

$file = new SplFileObject($path);
$file->seek(100);
echo 'SplFileObject key() after seek(100): ', $file->key(), "\n";

$temp = new SplTempFileObject();
$temp->fwrite("line 0\nline 1\nline 2\n");
$temp->seek(100);
echo 'SplTempFileObject key() after seek(100): ', $temp->key(), "\n";

unlink($path);
```

Output on PHP 8.6.0:

```text
key() after three extra next() calls: 3
SplFileObject key() after seek(100): 3
SplTempFileObject key() after seek(100): 3
```

Output of the same script on PHP 8.5.13:

```text
key() after three extra next() calls: 7
SplFileObject key() after seek(100): 3
SplTempFileObject key() after seek(100): 2
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L243-L245

### DirectoryIterator::key() and DirectoryIterator::current() return types

New behaviour: `DirectoryIterator::key()` now returns `int|string`, and `DirectoryIterator::current()` returns `string|SplFileInfo|static`. In the example, PHP 8.5.13 reports `mixed` as the tentative return type of both methods.

Affected: subclasses of `DirectoryIterator` that override `key()` or `current()` with a return type that is not compatible with the new types. They get the tentative return type deprecation shown below.

```php
<?php
foreach (['key', 'current'] as $name) {
    $method = new ReflectionMethod(DirectoryIterator::class, $name);
    echo "DirectoryIterator::$name(): ", $method->getTentativeReturnType(), "\n";
}

class Listing extends DirectoryIterator
{
    public function key(): mixed
    {
        return parent::key();
    }
}
```

Output on PHP 8.6.0:

```text
Deprecated: Return type of Listing::key(): mixed should either be compatible with DirectoryIterator::key(): string|int, or the #[\ReturnTypeWillChange] attribute should be used to temporarily suppress the notice in Standard input code on line 9
DirectoryIterator::key(): string|int
DirectoryIterator::current(): SplFileInfo|static|string
```

Output of the same script on PHP 8.5.13:

```text
DirectoryIterator::key(): mixed
DirectoryIterator::current(): mixed
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L246-L247

## Standard

### array_intersect() string conversion order

Old behaviour: `array_intersect()` converted values to strings during sort comparisons.

New behaviour: `array_intersect()` with at least two arrays converts values to strings while scanning its inputs. This can change the number and order of conversion warnings and `__toString()` calls, which conversion exception is reached, and the result for stateful `__toString()` implementations. Argument types are validated before checking for empty arrays or converting values, so an invalid later argument can suppress conversion side effects from earlier arrays. Values are not converted if any input array is empty.

Affected: calls whose arrays contain objects with `__toString()` methods that have side effects or state, or values whose conversion emits warnings (such as nested arrays).

```php
<?php
class Counter
{
    public static int $calls = 0;

    public function __construct(private string $value) {}

    public function __toString(): string
    {
        self::$calls++;
        return $this->value;
    }
}

$result = array_intersect(
    [new Counter('a'), new Counter('b'), new Counter('c')],
    [new Counter('c'), new Counter('a')],
);

echo '__toString() calls: ', Counter::$calls, "\n";
echo 'result keys: ', implode(',', array_keys($result)), "\n";

Counter::$calls = 0;
array_intersect([new Counter('a'), new Counter('b')], []);
echo '__toString() calls with an empty input array: ', Counter::$calls, "\n";
```

Output on PHP 8.6.0:

```text
__toString() calls: 5
result keys: 0,2
__toString() calls with an empty input array: 0
```

Output of the same script on PHP 8.5.13:

```text
__toString() calls: 16
result keys: 0,2
__toString() calls with an empty input array: 2
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L250-L257

### trim(), rtrim() and ltrim() strip form feed by default

Old behaviour: the default character set of `trim()`, `rtrim()` and `ltrim()` was space, `\t`, `\n`, `\r`, `\0` and `\v`.

New behaviour: form feed (`\f`, 0x0C) is added to the default trimmed characters of `trim()`, `rtrim()` and `ltrim()`.

Affected: code that relies on the default call preserving leading or trailing form feed characters.

Adaptation: pass the characters explicitly as the second argument to keep the old set, as in the last line of the example.

```php
<?php
// json_encode() is used only to make the form feed visible as \f
echo json_encode(trim("\fHello World\f")), "\n";
echo json_encode(ltrim("\fHello World\f")), "\n";
echo json_encode(rtrim("\fHello World\f")), "\n";

// Passing the characters explicitly keeps the old default set.
echo json_encode(trim("\fHello World\f", " \n\r\t\v\0")), "\n";
```

Output on PHP 8.6.0:

```text
"Hello World"
"Hello World\f"
"\fHello World"
"\fHello World\f"
```

Output of the same script on PHP 8.5.13:

```text
"\fHello World\f"
"\fHello World\f"
"\fHello World\f"
"\fHello World\f"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L258-L260 | RFC: https://wiki.php.net/rfc/trim_form_feed

### array_filter() with an invalid $mode

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `array_filter()` raises a `ValueError` when an invalid `$mode` argument value is passed.

Affected: calls that pass an integer other than the constants named in the message.

```php
<?php
try {
    array_filter([1, 2], fn($value) => true, 99);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: array_filter(): Argument #3 ($mode) must be one of ARRAY_FILTER_USE_VALUE, ARRAY_FILTER_USE_KEY, or ARRAY_FILTER_USE_BOTH
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L261-L262

### array_change_key_case() with an invalid $case

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `array_change_key_case()` raises a `ValueError` when an invalid `$case` argument value is passed.

Affected: calls that pass an integer other than `CASE_LOWER` or `CASE_UPPER`.

```php
<?php
try {
    array_change_key_case(['a' => 1], 5);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: array_change_key_case(): Argument #2 ($case) must be either CASE_LOWER or CASE_UPPER
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L263-L264

### getenv() and putenv() with NUL bytes

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `getenv()` and `putenv()` raise a `ValueError` when the first argument contains NUL bytes.

Affected: code that passes unvalidated strings as variable names or assignments.

```php
<?php
try {
    getenv("PATH\0x");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    putenv("FOO\0BAR=1");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: getenv(): Argument #1 ($name) must not contain any null bytes
ValueError: putenv(): Argument #1 ($assignment) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L265-L266

### dl() with NUL bytes

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `dl()` raises a `ValueError` when the `$extension_filename` argument contains NUL bytes.

```php
<?php
try {
    dl("missing\0.so");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: dl(): Argument #1 ($extension_filename) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L267-L268

### openlog() with NUL bytes in $prefix

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `openlog()` raises a `ValueError` when the `$prefix` argument contains NUL bytes.

```php
<?php
try {
    openlog("app\0x", LOG_PID, LOG_USER);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: openlog(): Argument #1 ($prefix) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L269-L270

### parse_str() with NUL bytes

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `parse_str()` raises a `ValueError` when the `$string` argument contains NUL bytes.

Affected: code that parses raw query strings or request bodies that can contain NUL bytes.

```php
<?php
try {
    parse_str("a=1&b=\0", $result);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: parse_str(): Argument #1 ($string) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L271-L272

### setlocale() NUL bytes and array arguments

Old behaviour: a locale name containing NUL bytes was silently truncated. `UPGRADING` does not describe the previous handling of arrays in later arguments.

New behaviour:

- `setlocale()` raises a `ValueError` when a locale name contains NUL bytes.
- Arrays are accepted only for the `$locales` argument. Passing an array as a later variadic locale argument throws a `TypeError`.
- Passing any additional locale arguments when `$locales` is an array throws an `ArgumentCountError`.

Affected: calls that pass a locale name containing a NUL byte, and calls that mix an array with further locale arguments.

Adaptation: pass either one array of candidates or a list of string arguments, not both.

```php
<?php
try {
    setlocale(LC_ALL, "C\0x");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    setlocale(LC_ALL, 'invalid_locale', ['C']);
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    setlocale(LC_ALL, ['invalid_locale'], 'C');
} catch (ArgumentCountError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

// An array is still accepted as the $locales argument.
var_dump(setlocale(LC_ALL, ['invalid_locale', 'C']));
```

Output on PHP 8.6.0:

```text
ValueError: setlocale(): Argument #2 ($locales) must not contain any null bytes
TypeError: setlocale(): Argument #3 must be of type ?string, array given
ArgumentCountError: setlocale() expects exactly 2 arguments when argument #2 ($locales) is an array, 3 given
string(1) "C"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L273-L278

### linkinfo() with an empty $path

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `linkinfo()` raises a `ValueError` when the `$path` argument is empty.

```php
<?php
try {
    linkinfo('');
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: linkinfo(): Argument #1 ($path) must not be empty
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L279-L279

### pathinfo() with an invalid $flags

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `pathinfo()` raises a `ValueError` when an invalid `$flags` argument value is passed.

Affected: calls that pass an integer that is not one of the `PATHINFO_*` constants.

```php
<?php
try {
    pathinfo('/tmp/file.txt', 99);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: pathinfo(): Argument #2 ($flags) must be one of the PATHINFO_* constants
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L280-L281

### scandir() with an invalid $sorting_order

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `scandir()` raises a `ValueError` when an invalid `$sorting_order` argument value is passed.

Affected: calls that pass an integer other than the `SCANDIR_SORT_*` constants named in the message.

```php
<?php
try {
    scandir('/tmp', 5);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: scandir(): Argument #2 ($sorting_order) must be one of the SCANDIR_SORT_ASCENDING, SCANDIR_SORT_DESCENDING, or SCANDIR_SORT_NONE constants
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L282-L283

### number_format() $decimals range

Old behaviour: very large positive `$decimals` values were silently clamped.

New behaviour: `number_format()` raises a `ValueError` when `$decimals` is outside the integer range.

```php
<?php
try {
    number_format(1.5, PHP_INT_MAX);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: number_format(): Argument #2 ($decimals) must be between -2147483648 and 2147483647
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L284-L285

### sleep() upper limit

Old behaviour: a value above the platform limit was allowed to overflow.

New behaviour: `sleep()` raises a `ValueError` when `$seconds` is greater than the platform limit (`UINT_MAX` seconds, or `UINT_MAX / 1000` seconds on Windows).

```php
<?php
try {
    sleep(PHP_INT_MAX);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: sleep(): Argument #1 ($seconds) must be between 0 and 4294967295
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L286-L288

### usleep() upper limit

Old behaviour: a value above `UINT_MAX` was allowed to overflow.

New behaviour: `usleep()` raises a `ValueError` when `$microseconds` is greater than `UINT_MAX`.

```php
<?php
try {
    usleep(PHP_INT_MAX);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: usleep(): Argument #1 ($microseconds) must be between 0 and 4294967295
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L289-L290

### proc_open() with NUL bytes in $cwd

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `proc_open()` raises a `ValueError` when the `$cwd` argument contains NUL bytes.

```php
<?php
try {
    proc_open('true', [], $pipes, "/tmp\0x");
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: proc_open(): Argument #4 ($cwd) must not contain any null bytes
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L291-L292

### base_convert(), bindec(), hexdec() and octdec() precision notice

Old behaviour: no diagnostic was raised when the number could not be converted precisely (see the PHP 8.5.13 output below).

New behaviour: `base_convert()`, `bindec()`, `hexdec()` and `octdec()` raise a notice when they cannot precisely convert the given number. The return values in the example are the same on both versions.

Affected: code that converts numbers larger than `PHP_INT_MAX`, and applications whose error handler turns notices into exceptions.

```php
<?php
var_dump(hexdec('ffffffffffffffffff'));
var_dump(bindec(str_repeat('1', 70)));
var_dump(octdec('7777777777777777777777777'));
var_dump(base_convert('zzzzzzzzzzzzzzzzzzzz', 36, 10));
```

Output on PHP 8.6.0:

```text
Notice: Input number is larger than PHP_INT_MAX, precision has been lost in conversion in Standard input code on line 2
float(4.722366482869645E+21)

Notice: Input number is larger than PHP_INT_MAX, precision has been lost in conversion in Standard input code on line 3
float(1.1805916207174113E+21)

Notice: Input number is larger than PHP_INT_MAX, precision has been lost in conversion in Standard input code on line 4
float(3.777893186295716E+22)

Notice: Input number is larger than PHP_INT_MAX, precision has been lost in conversion in Standard input code on line 5
string(32) "13367494538843734446048484080688"
```

Output of the same script on PHP 8.5.13:

```text
float(4.722366482869645E+21)
float(1.1805916207174113E+21)
float(3.777893186295716E+22)
string(32) "13367494538843734446048484080688"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L293-L294

### File status functions with NUL bytes in $filename

New behaviour: the following functions raise a `ValueError` when the `$filename` argument contains NUL bytes: `fileperms()`, `fileinode()`, `filesize()`, `fileowner()`, `filegroup()`, `fileatime()`, `filemtime()`, `filectime()`, `filetype()`, `is_writable()`, `is_readable()`, `is_executable()`, `is_file()`, `is_dir()`, `is_link()`, `file_exists()`, `lstat()` and `stat()`.

Old behaviour: `UPGRADING` does not describe it. In the comparison below, PHP 8.5.13 returns `false` for all three calls and emits a warning for `filesize()`.

Affected: code that calls these functions with unvalidated paths and expects `false` for an invalid path, for example `file_exists($userInput)`.

```php
<?php
$functions = [
    'fileperms', 'fileinode', 'filesize', 'fileowner', 'filegroup', 'fileatime',
    'filemtime', 'filectime', 'filetype', 'is_writable', 'is_readable',
    'is_executable', 'is_file', 'is_dir', 'is_link', 'file_exists', 'lstat', 'stat',
];

foreach ($functions as $function) {
    try {
        $function("/tmp\0/x");
    } catch (ValueError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
ValueError: fileperms(): Argument #1 ($filename) must not contain any null bytes
ValueError: fileinode(): Argument #1 ($filename) must not contain any null bytes
ValueError: filesize(): Argument #1 ($filename) must not contain any null bytes
ValueError: fileowner(): Argument #1 ($filename) must not contain any null bytes
ValueError: filegroup(): Argument #1 ($filename) must not contain any null bytes
ValueError: fileatime(): Argument #1 ($filename) must not contain any null bytes
ValueError: filemtime(): Argument #1 ($filename) must not contain any null bytes
ValueError: filectime(): Argument #1 ($filename) must not contain any null bytes
ValueError: filetype(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_writable(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_readable(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_executable(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_file(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_dir(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_link(): Argument #1 ($filename) must not contain any null bytes
ValueError: file_exists(): Argument #1 ($filename) must not contain any null bytes
ValueError: lstat(): Argument #1 ($filename) must not contain any null bytes
ValueError: stat(): Argument #1 ($filename) must not contain any null bytes
```

The same three calls on both versions:

```php
<?php
$path = "/tmp\0/x";

foreach (['filesize', 'is_file', 'file_exists'] as $function) {
    try {
        var_dump($function($path));
    } catch (ValueError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}
```

Output on PHP 8.6.0:

```text
ValueError: filesize(): Argument #1 ($filename) must not contain any null bytes
ValueError: is_file(): Argument #1 ($filename) must not contain any null bytes
ValueError: file_exists(): Argument #1 ($filename) must not contain any null bytes
```

Output of the same script on PHP 8.5.13:

```text
Warning: filesize(): Filename contains null byte in Standard input code on line 6
bool(false)
bool(false)
bool(false)
```

Adaptation that gives the same result on both versions: reject the path before calling the function.

```php
<?php
$path = "/tmp\0/x";

// Works the same on PHP 8.5 and PHP 8.6: reject the path before calling the function.
var_dump(!str_contains($path, "\0") && file_exists($path));
```

Output on PHP 8.6.0:

```text
bool(false)
```

Output of the same script on PHP 8.5.13:

```text
bool(false)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L295-L314

### unpack() endianness modifiers and element names

Old behaviour: a `<` or `>` directly after a format code was the first character of the element name, so `s<value` produced the key `<value`.

New behaviour: `unpack()` reads a `<` or `>` immediately following a format code as an endianness modifier. Formats such as `s<value` now produce the key `value` instead of `<value`, and `C>name` raises a `ValueError` because the `C` format code accepts no endianness modifier. A name starting with these characters is unaffected when a repeater precedes it, as in `s1<value`.

Affected: `unpack()` format strings whose element names start with `<` or `>`.

Adaptation: put a repeater before such a name (`s1<value`), or rename the element.

> Note: the RFC text states that there are no backward compatibility concerns. `UPGRADING` lists this change as backward incompatible, and the run below confirms the difference.

```php
<?php
$data = pack('v', 258);

var_dump(unpack('s<value', $data));
var_dump(unpack('s1<value', $data));

try {
    unpack('C>name', $data);
} catch (ValueError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
array(1) {
  ["value"]=>
  int(258)
}
array(1) {
  ["<value"]=>
  int(258)
}
ValueError: Endianness modifier is not supported for format code 'C'
```

Output of the same script on PHP 8.5.13:

```text
array(1) {
  ["<value"]=>
  int(258)
}
array(1) {
  ["<value"]=>
  int(258)
}
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L315-L321 | RFC: https://wiki.php.net/rfc/pack-unpack-endianness-signed-integers-support

## Sysvshm

### shm_attach() key range

Old behaviour: a `$key` outside the platform's `key_t` range was truncated and passed to the operating system.

New behaviour: `shm_attach()` raises a `ValueError` when the `$key` argument is outside the platform's `key_t` range.

```php
<?php
try {
    shm_attach(PHP_INT_MAX);
    echo "no error\n";
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
ValueError: shm_attach(): Argument #1 ($key) is out of range
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L324-L326

## URI

### Uri\WhatWg\Url validation error order

Old behaviour: multiple validation errors were reported in the reverse of the order in which they were detected.

New behaviour: `__construct()`, `parse()` and the `with*()` methods of `Uri\WhatWg\Url`, and `Uri\WhatWg\UrlBuilder::build()`, report validation errors in the order in which they are detected. This reverses the order of multiple errors compared to PHP 8.5.

Affected: code that reads a specific position of the `$softErrors` array or of `Uri\WhatWg\InvalidUrlException::$errors`, for example the first element.

```php
<?php
$softErrors = [];
Uri\WhatWg\Url::parse(' https://user@example.com/\x', null, $softErrors);

foreach ($softErrors as $error) {
    echo $error->type->name, ' at ', var_export($error->context, true), "\n";
}
```

Output on PHP 8.6.0:

```text
InvalidUrlUnit at ' https://user@example.com/\\x'
InvalidCredentials at '@example.com/\\x'
InvalidReverseSoldius at '\\x'
```

Output of the same script on PHP 8.5.13:

```text
InvalidReverseSoldius at '\\x'
InvalidCredentials at '@example.com/\\x'
InvalidUrlUnit at ' https://user@example.com/\\x'
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L329-L332

### Uri\WhatWg\Url::__construct() $softErrors after an exception

Old behaviour: when URL processing threw an exception, the variable passed as `$softErrors` kept its previous value.

New behaviour: `Uri\WhatWg\Url::__construct()` sets `$softErrors` to an empty array when URL processing throws an exception. URL validation errors remain available in the `Uri\WhatWg\InvalidUrlException::$errors` property.

Affected: code that reuses one `$softErrors` variable across several constructor calls and reads it after a failure.

```php
<?php
$softErrors = 'previous value';
try {
    new Uri\WhatWg\Url('https://exa mple.com/', null, $softErrors);
} catch (Uri\WhatWg\InvalidUrlException $e) {
    var_dump($softErrors);
    echo count($e->errors), " error(s) on the exception\n";
}
```

Output on PHP 8.6.0:

```text
array(0) {
}
1 error(s) on the exception
```

Output of the same script on PHP 8.5.13:

```text
string(14) "previous value"
1 error(s) on the exception
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L333-L336

## Zip

### ZipArchive::extractTo() $files entry types

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `ZipArchive::extractTo()` raises a `TypeError` for the `$files` argument if one or more of the entries is not a string.

```php
<?php
$path = sys_get_temp_dir() . '/example-' . bin2hex(random_bytes(4)) . '.zip';
$zip = new ZipArchive();
$zip->open($path, ZipArchive::CREATE);
$zip->addFromString('a.txt', 'a');
$zip->close();

$zip->open($path);
try {
    $zip->extractTo(sys_get_temp_dir(), ['a.txt', 123]);
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
$zip->close();
unlink($path);
```

Output on PHP 8.6.0:

```text
TypeError: ZipArchive::extractTo(): Argument #2 ($files) must only have elements of type string, int given
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L339-L340

### ZipArchive::addGlob() and ZipArchive::addPattern() option types

Old behaviour: a wrongly typed option emitted a warning.

New behaviour: `ZipArchive::addGlob()` and `ZipArchive::addPattern()` raise a `TypeError` when the `remove_all_path` option is not of type `bool`, or when the `comp_method`, `comp_flags` or `enc_method` options are not of type `int`. Numeric strings are coerced.

Affected: calls that pass these options as non-numeric strings or other types.

```php
<?php
$path = sys_get_temp_dir() . '/example-' . bin2hex(random_bytes(4)) . '.zip';
$zip = new ZipArchive();
$zip->open($path, ZipArchive::CREATE);

$calls = [
    fn() => $zip->addGlob('/nonexistent/*.txt', 0, ['remove_all_path' => 'yes']),
    fn() => $zip->addGlob('/nonexistent/*.txt', 0, ['comp_method' => 'deflate']),
    fn() => $zip->addGlob('/nonexistent/*.txt', 0, ['comp_method' => 8, 'comp_flags' => 'best']),
    fn() => $zip->addPattern('/\.txt$/', '/nonexistent', ['enc_method' => 'aes']),
];

foreach ($calls as $call) {
    try {
        $call();
    } catch (TypeError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}

// Numeric strings are coerced to int.
var_dump($zip->addGlob('/nonexistent/*.txt', 0, ['comp_method' => '8']));
```

Output on PHP 8.6.0:

```text
TypeError: Option "remove_all_path" must be of type bool, string given
TypeError: Option "comp_method" must be of type int, string given
TypeError: Option "comp_flags" must be of type int, string given
TypeError: Option "enc_method" must be of type int, string given
array(0) {
}
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L341-L344

### ZipArchive serialization

Old behaviour: `UPGRADING` does not describe the previous result of serializing a `ZipArchive`.

New behaviour: serializing or unserializing a `ZipArchive` throws an `Exception`.

Affected: code that passes `ZipArchive` objects to `serialize()` / `unserialize()`, directly or as part of a larger object graph (sessions, caches, queues).

```php
<?php
$zip = new ZipArchive();

try {
    serialize($zip);
} catch (Exception $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}

try {
    unserialize('O:10:"ZipArchive":0:{}');
} catch (Exception $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
Exception: Serialization of 'ZipArchive' is not allowed, override __serialize() and __unserialize() to implement it
Exception: Unserialization of 'ZipArchive' is not allowed, override __serialize() and __unserialize() to implement it
```

Adaptation, from `UPGRADING`: a subclass can override `__serialize()` and `__unserialize()` to round-trip through `ZipArchive::closeString()` and `ZipArchive::openString()`.

```php
<?php
class SerializableZip extends ZipArchive
{
    public function __serialize(): array
    {
        return ['data' => $this->closeString()];
    }

    public function __unserialize(array $data): void
    {
        $this->openString($data['data']);
    }
}

$zip = new SerializableZip();
$zip->openString();
$zip->addFromString('a.txt', 'hello');

$copy = unserialize(serialize($zip));
var_dump($copy->getFromName('a.txt'));
```

Output on PHP 8.6.0:

```text
string(5) "hello"
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L345-L347

## Zlib

### deflate_init() option value types

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `deflate_init()` raises a `TypeError` when the value for option `level`, `memory`, `window` or `strategy` is not of type `int`.

Affected: calls that pass option values as non-numeric strings or other non-integer types. In the example a numeric string is accepted.

```php
<?php
foreach (['level', 'memory', 'window', 'strategy'] as $option) {
    try {
        deflate_init(ZLIB_ENCODING_DEFLATE, [$option => 'high']);
    } catch (TypeError $e) {
        echo get_class($e), ': ', $e->getMessage(), "\n";
    }
}

// A numeric string is converted to int.
var_dump(deflate_init(ZLIB_ENCODING_DEFLATE, ['level' => '9']) instanceof DeflateContext);
```

Output on PHP 8.6.0:

```text
TypeError: deflate_init(): Argument #2 ($options) the value for option "level" must be of type int, string given
TypeError: deflate_init(): Argument #2 ($options) the value for option "memory" must be of type int, string given
TypeError: deflate_init(): Argument #2 ($options) the value for option "window" must be of type int, string given
TypeError: deflate_init(): Argument #2 ($options) the value for option "strategy" must be of type int, string given
bool(true)
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L350-L351

### inflate_init() window option type

Old behaviour: `UPGRADING` does not describe the previous handling.

New behaviour: `inflate_init()` raises a `TypeError` when the value for option `window` is not of type `int`.

```php
<?php
try {
    inflate_init(ZLIB_ENCODING_DEFLATE, ['window' => 'wide']);
} catch (TypeError $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

Output on PHP 8.6.0:

```text
TypeError: inflate_init(): Argument #2 ($options) the value for option "window" must be of type int, string given
```

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L352-L353

## Removed Extensions and SAPIs

Section 8 of `UPGRADING`, "Removed Extensions and SAPIs", consists of its heading only. No extension and no SAPI is listed as removed in PHP 8.6.0.

Source: https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L958-L961
