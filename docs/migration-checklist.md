# PHP 8.5 to 8.6 migration checklist

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

An ordered list of checks for moving a codebase from PHP 8.5 to PHP 8.6.0. Every item is derived from an entry of the `UPGRADING` file at the php-src tag `php-8.6.0` and ends with the link to that entry, with one exception that is taken from `NEWS`. The checklist covers section 1 ("Backward Incompatible Changes"), section 4 ("Deprecated Functionality") and section 11 ("Changes to INI File Handling") of `UPGRADING`, and the entries of the other sections that call for a check, which are in the group "Other changes worth checking". The entries of `UPGRADING` that are not in the checklist are in `extensions.md` and `other-changes.md`. Details, examples and real output for each item are in `backward-incompatible-changes.md` and `deprecations.md`, and for the group "Other changes worth checking" in `extensions.md` and `other-changes.md`. Within each group, the changes most likely to affect ordinary application code come first.

## Removed functionality

`UPGRADING` for PHP 8.6.0 lists no removed function, class, constant, INI setting, extension or SAPI; its section 8, "Removed Extensions and SAPIs", is empty (https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L958-L961). The items below are the entries that make something impossible that was possible before.

- [ ] Find Phar archives that are included under a path where `.phar` occurs only in a directory name or as part of a longer extension such as `.pharma`. They are no longer interpreted as Phar archives automatically; the filename itself must carry `.phar` as an extension. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L138-L141
- [ ] Find `ZipArchive` objects that reach `serialize()` or `unserialize()` (directly, or inside objects stored in sessions, caches or queues). Both now throw an `Exception`; if the round trip is needed, use a subclass that overrides `__serialize()` and `__unserialize()` with `ZipArchive::closeString()` and `ZipArchive::openString()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L345-L347
- [ ] Check every class that extends `SplObjectStorage` and overrides `getHash()`: the method must not modify any `SplObjectStorage` instance, otherwise an `Error` is thrown. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L235-L236
- [ ] Remove `clone` of COM `variant` objects; cloning them is no longer possible. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L31-L32
- [ ] Remove `LIBXML_XINCLUDE` from the `$options` passed to `Dom\XMLDocument::createFromString()` and `Dom\XMLDocument::createFromFile()`; it now throws a `ValueError`. This change is recorded in `NEWS`, not in `UPGRADING`. https://github.com/php/php-src/blob/php-8.6.0/NEWS#L213-L214

## Behaviour changes in the language

- [ ] Review by-reference loops (`foreach ($array as &$value)`) that delete from, copy, or append to the iterated array inside the loop. They may now visit elements that were skipped before. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L23-L25
- [ ] Review `current()`, `key()` and `next()` calls when an internal pointer rests on a deleted element and the array undergoes copy-on-write; that pointer now moves to the next surviving element. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L23-L25
- [ ] Review classes whose `__isset()` assigns the property it is asked about. For `??` and `empty()`, PHP now uses the value written by `__isset()` and no longer calls `__get()`. `isset()` is unaffected. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L26-L28

## Behaviour changes in extensions

Session:

- [ ] `session.use_strict_mode` now defaults to `1`. If a custom session handler accepts externally supplied session IDs that have no storage entry, implement `validateId()` / `create_sid()` or set `session.use_strict_mode=0` explicitly. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180
- [ ] `session.cookie_httponly` now defaults to `1`. If JavaScript reads the session cookie through `document.cookie`, set `session.cookie_httponly=0` explicitly. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180
- [ ] `session.cookie_samesite` now defaults to `Lax`. If the application depends on the session cookie being sent with cross-site POST submissions, set `session.cookie_samesite="None"` and `session.cookie_secure=1` explicitly. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180
- [ ] Replace checks of `session_encode() === false` that detect an empty session: an empty session now gives `''`, and `false` means the data could not be encoded. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L151-L154
- [ ] In custom session handlers that implement `SessionUpdateTimestampHandlerInterface` and rely on `write()` being called with empty data (for example to destroy the session), put the same logic into `updateTimestamp()`; with `session.lazy_write` enabled it is now called instead of `write()` for sessions that stay empty. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L155-L162
- [ ] In subclasses of `SessionHandler` that define `validateId()` without a return type, declare it as `validateId(string $id): bool`; `SessionHandler::validateId()` now exists with a tentative `bool` return type. Also check subclasses that override `open()` without calling `parent::open()`: they emit a warning when an ID is validated. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L181-L186
- [ ] Make sure `session.cookie_path`, `session.cookie_domain` and `session.cache_limiter` are never set to values containing NUL bytes; such a value now emits a warning and leaves the setting unchanged. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L144-L148
- [ ] Make sure `session_module_name()` is never called with a name containing NUL bytes; it now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L149-L150

Strings, arrays and files (ext/standard):

- [ ] Check calls to `trim()`, `rtrim()` and `ltrim()` without a second argument on data where a leading or trailing form feed (`\f`) must be preserved; `\f` is now trimmed by default. Pass the character list explicitly to keep the old set. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L258-L260
- [ ] Check calls to `fileperms()`, `fileinode()`, `filesize()`, `fileowner()`, `filegroup()`, `fileatime()`, `filemtime()`, `filectime()`, `filetype()`, `is_writable()`, `is_readable()`, `is_executable()`, `is_file()`, `is_dir()`, `is_link()`, `file_exists()`, `lstat()` and `stat()` that receive unvalidated paths: a NUL byte in `$filename` now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L295-L314
- [ ] Check `getenv()` and `putenv()` calls with unvalidated first arguments: a NUL byte now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L265-L266
- [ ] Check `parse_str()` calls on raw input: a NUL byte in `$string` now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L271-L272
- [ ] Check `proc_open()` calls: a NUL byte in `$cwd` now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L291-L292
- [ ] Check `setlocale()` calls: a locale name with a NUL byte throws a `ValueError`, an array is accepted only as the `$locales` argument (`TypeError` otherwise), and no further locale arguments may follow an array (`ArgumentCountError`). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L273-L278
- [ ] Check `dl()` and `openlog()` calls: a NUL byte in `$extension_filename` or `$prefix` now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L267-L270
- [ ] Check that `array_filter()` receives only a valid `$mode`, and `array_change_key_case()` only `CASE_LOWER` or `CASE_UPPER`; other values now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L261-L264
- [ ] Check that `pathinfo()` receives only `PATHINFO_*` constants as `$flags` and `scandir()` only `SCANDIR_SORT_*` constants as `$sorting_order`; other values now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L280-L283
- [ ] Check `linkinfo()` calls for an empty `$path`, which now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L279-L279
- [ ] Check `number_format()` calls for `$decimals` values outside the integer range, which now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L284-L285
- [ ] Check `sleep()` and `usleep()` calls for arguments above the platform limit (`UINT_MAX`; `UINT_MAX / 1000` seconds for `sleep()` on Windows), which now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L286-L290
- [ ] Expect a notice from `base_convert()`, `bindec()`, `hexdec()` and `octdec()` when the number cannot be converted precisely; adjust error handlers that turn notices into exceptions. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L293-L294
- [ ] Check `unpack()` format strings for element names that start with `<` or `>` directly after a format code (`s<value`). The character is now an endianness modifier; put a repeater before the name (`s1<value`) or rename the element. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L315-L321
- [ ] Check `array_intersect()` calls on arrays that contain objects with `__toString()` or values whose string conversion warns: the number and order of conversions changed, nothing is converted when any input array is empty, and an invalid later argument now fails before any value is converted. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L250-L257

PCRE:

- [ ] Check the result of `preg_grep()` for `false` before using it as an array; on a PCRE execution error (for example malformed UTF-8 with `/u`) it now returns `false` instead of a partial array. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L119-L121

SPL:

- [ ] Review code that calls `SplFileObject::next()` without a preceding `current()` (for example to skip a header line): `next()` now advances, so the following `current()` returns the new line. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L237-L239
- [ ] Review code that mixes `SplFileObject::fgets()` and `current()`: `current()` no longer returns the line `fgets()` just returned. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L240-L242
- [ ] Review code that reads `SplFileObject::key()` after `next()` or `seek()` went past EOF; the value changed. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L243-L245
- [ ] In subclasses of `DirectoryIterator`, make the return types of overridden `key()` and `current()` compatible with `int|string` and `string|SplFileInfo|static`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L246-L247

DOM, SimpleXML and URI:

- [ ] Update code and tests that match the error message for writing to read-only DOM properties; it is now `Cannot modify private(set) property <class>::$<prop> from global scope`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L40-L47
- [ ] Check array access on `Dom\DtdNamedNodeMap` objects: a negative index returns `null`, and an index above `INT_MAX` throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L48-L52
- [ ] Check `new SimpleXMLElement()` calls on unvalidated input: NUL bytes in `$data` now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L194-L199
- [ ] Review code that reads a fixed position of `$softErrors` or `Uri\WhatWg\InvalidUrlException::$errors`; errors are now reported in the order in which they are detected, the reverse of PHP 8.5. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L329-L332
- [ ] Review code that reads the `$softErrors` variable after `new Uri\WhatWg\Url()` threw; it is now set to an empty array. Use `Uri\WhatWg\InvalidUrlException::$errors`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L333-L336

Sodium, Curl, Zip and Zlib:

- [ ] Where `SodiumException` is caught around `sodium_crypto_pwhash()`, `sodium_crypto_pwhash_str()`, `sodium_crypto_pwhash_scryptsalsa208sha256()` or `sodium_crypto_pwhash_scryptsalsa208sha256_str()` to handle out-of-range arguments, catch `ValueError` as well. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L226-L232
- [ ] Check `CURLOPT_READFUNCTION` callbacks: returning an integer other than `0`, `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE` now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L35-L37
- [ ] Check that the `$files` array passed to `ZipArchive::extractTo()` contains only strings; other entries now throw a `TypeError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L339-L340
- [ ] Check the options passed to `ZipArchive::addGlob()` and `ZipArchive::addPattern()`: `remove_all_path` must be `bool`, and `comp_method`, `comp_flags` and `enc_method` must be `int` (numeric strings are coerced); other types now throw a `TypeError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L341-L344
- [ ] Check the options passed to `deflate_init()` (`level`, `memory`, `window`, `strategy`) and `inflate_init()` (`window`): values that are not of type `int` now throw a `TypeError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L350-L353

GMP:

- [ ] Check GMP calls that take numbers as strings from external input: a string containing NUL bytes now throws a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L75-L76
- [ ] Check `gmp_fact()`, and the second argument of `gmp_pow()`, `gmp_binomial()`, `gmp_root()` and `gmp_rootrem()`, for values that do not fit into an unsigned long; they now throw a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L68-L71
- [ ] Check `<<`, `>>` and `**` on `GMP` objects with a `GMP` right operand outside the unsigned long range; they now throw a `ValueError` instead of truncating. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L72-L74
- [ ] Update code and tests that match the `gmp_powm()` modulo-by-zero message; it now includes the function name and the argument index. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L77-L78

Intl and mbstring:

- [ ] Check the return value of `Collator::sort()`, `collator_sort()`, `Collator::asort()` and `collator_asort()`: conversion failures now return `false` (or throw `IntlException` with `intl.use_exceptions`) instead of warning and comparing an empty string. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L103-L107
- [ ] Pass an `int` variable as the offset argument of `IntlDateFormatter::parse()` / `datefmt_parse()` and `IntlDateFormatter::localtime()` / `datefmt_localtime()`; a value that cannot be read as an int, such as a non-numeric string, now throws a `TypeError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L99-L102
- [ ] Pass an `int` as `$type` to `IntlBreakIterator::getPartsIterator()`; the parameter type changed from `string` to `int`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L91-L92
- [ ] Replace `false` checks on `IntlBreakIterator::getLocale()` for an invalid type with handling of the `ValueError` it now raises. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L86-L88
- [ ] Where a non-stringable object can reach an Intl API as a time zone, expect a `TypeError` instead of an `Error`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L81-L82
- [ ] Review calls to `IntlIterator::current()` made before the iterator is positioned or after it became invalid; they now return `null`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L83-L85
- [ ] Review type checks on values parsed by `MessageFormatter::parse()` and `MessageFormatter::parseMessage()`: `PHP_INT_MIN` is now returned as `int` on 64-bit platforms, not `float`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L89-L90
- [ ] Check `UConverter::transcode()` calls for `from_subst` or `to_subst` values longer than 127 bytes; they are now rejected. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L93-L95
- [ ] Update code and tests that match the `ResourceBundle::get()` / `resourcebundle_get()` message for lookups with fallback disabled; it now reads `without fallback to <locale>`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L96-L98
- [ ] Re-run tests that depend on mbstring's Unicode character data; the tables were updated to Unicode 18.0. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L110-L110

Other extensions:

- [ ] Check `Phar::mungServer()` calls for values other than `PHP_SELF`, `REQUEST_URI`, `SCRIPT_FILENAME` and `SCRIPT_NAME`; an invalid value now raises an exception instead of being ignored. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L131-L132
- [ ] When upgrading from PHP 8.5.7 or earlier, check `Phar::addEmptyDir()` calls: `/.phar` paths are now rejected like `.phar` paths, and names that merely share the `.phar` prefix are ordinary directories. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L133-L137
- [ ] Use string keys only in the `classmap` option of `SoapClient` and `SoapServer`; arrays containing integer keys now raise a `ValueError`, and a non-array value a `TypeError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L202-L206
- [ ] Check WSDL documents for out-of-range integer values in occurrence constraints and integer restriction facets, and for negative `minOccurs` / `maxOccurs`; they are now rejected. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L207-L209
- [ ] Update code and tests that compare the SOAP error message `Encoding: Violation of encoding rules`; encoding errors now name the affected type or failing operation. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L210-L213
- [ ] Check `pcntl_alarm()` arguments (must not be negative or above the platform's `UINT_MAX`) and pass a list array as `$args` to `pcntl_exec()`; both now raise a `ValueError` otherwise. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L113-L116
- [ ] For `socket_set_option()` with `SO_ATTACH_REUSEPORT_CBPF`, pass an `int` `$value` and the level `SOL_SOCKET`; note that a `$value` of `0` now really detaches the reuseport filter. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L216-L223
- [ ] Check `shmop_open()` keys against the platform's `key_t` range; an out-of-range key now raises a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L189-L191
- [ ] Check `shm_attach()` keys against the platform's `key_t` range; an out-of-range key now raises a `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L324-L326
- [ ] Replace `false` checks on `ftp_nb_fget()`, `ftp_nb_fput()`, `ftp_nb_get()` and `ftp_nb_put()` for "connection is already transferring" with handling of the `Error` they now throw. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L55-L58
- [ ] Check the array arguments of `imagesetstyle()`, `imagefilter()` and `imagecrop()`, and the `$options` argument of `imageaffinematrixget()` (`array|float`); wrong types or values now raise a `TypeError` / `ValueError`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L61-L65
- [ ] Update code and tests that depend on which argument `pg_fetch_object()` names in its `ValueError` for non-empty `$constructor_args` on a class without a constructor (now `$constructor_args`), or on a row being fetched before a non-instantiable class is reported. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L124-L128

## INI changes

- [ ] Review explicit settings of `session.use_strict_mode`, `session.cookie_httponly` and `session.cookie_samesite` in `php.ini` and in code; where they are absent, the new defaults `1`, `1` and `Lax` apply (see the Session items above). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180
- [ ] Review code that changes `mbstring.detect_order` at runtime with `ini_set()`: the change now takes effect for `mb_detect_order()`. Setting it to `NULL` or an empty string at runtime leaves the previously configured detection order unchanged. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1077-L1081
- [ ] Check that `mysqli.default_port` is between 0 and 65535 inclusive; the value is now validated. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1084-L1085
- [ ] Decide whether to enable the new `error_include_args` option. It is off by default; when enabled, errors display all parameters as they were actually passed to the function (sensitive parameters are not displayed, and strings are truncated according to `zend.exception_string_param_max_len`). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1067-L1074
- [ ] If `opcache.jit_debug` is used, note the new flag `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC`: together with `ZEND_JIT_DEBUG_TRACE_EXIT_INFO` it prints the source of exit points in exit info output, in debug builds. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1088-L1090

## Other changes worth checking

These entries are outside sections 1, 4 and 11 of `UPGRADING`. Details are in `extensions.md` and `other-changes.md`.

- [ ] Check code that tests the return value of `fclose()`, `file_put_contents()` or `copy()`: they now return `false` when flushing or closing the stream fails; such failures were silently ignored before. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L784-L786
- [ ] Update code and tests that compare the output of `ReflectionClassConstant::__toString()`, `ReflectionConstant::__toString()` or other ways of printing class constants such as `ReflectionClass::__toString()`: constants with boolean values are now printed as `true` and `false` instead of `1` and an empty string. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L759-L763
- [ ] Check code that reads the `comment` or `number` property of the object returned by `mysqli_get_charset()`: `comment` is no longer present, and `number` (called "charsetnr" in `UPGRADING`) is now a constant `0`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L732-L735
- [ ] Regenerate custom compiled magic databases that come from older file versions (Fileinfo was upgraded to file 5.48), and update comparisons against `font/sfnt`: TrueType fonts are now detected as `font/ttf`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L967-L969
- [ ] On the official Windows builds, check code that reads `DOMDocument::$documentURI` of documents loaded from a local file: it now contains a native filesystem path instead of a file URI. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1100-L1103
- [ ] Adjust process supervisors and scripts that expect exit code 1 after a hard out-of-memory condition: PHP now calls `abort()` instead of `exit(1)`, which changes the exit code to 134 and possibly creates a core dump. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1114-L1115
- [ ] Check clients and tests of the built-in development server that expect the `Host` header of the request to be reflected; the server no longer reflects it. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L550-L551

## Deprecations to clean up

These still work in PHP 8.6.0 and emit `E_DEPRECATED` (one entry, marked below, emits a warning). Replacements and the exact messages are in `deprecations.md`.

Functions and constants:

- [ ] Replace `spl_object_hash()` with `spl_object_id()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L637-L639
- [ ] Replace `is_long()` and `is_integer()` with `is_int()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L677-L680
- [ ] Replace `is_double()` with `is_float()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L675-L676
- [ ] Replace `doubleval()` with `floatval()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L681-L682
- [ ] Remove the third argument from `define()` calls. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L580-L581
- [ ] Replace the Mbregex functions (`mb_ereg()`, `mb_ereg_replace()`, `mb_split()`, `mb_regex_encoding()` and the rest of the family). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L598-L600
- [ ] Replace `strcoll()` with `Collator::compare()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L683-L684
- [ ] Replace `SORT_LOCALE_STRING` with `Collator::sort()`, `Collator::asort()` or `Collator::sortWithSortKeys()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L685-L690
- [ ] Replace `metaphone()` with a userland phonetic matching library. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L660-L662
- [ ] Replace `spl_classes()` with `ReflectionExtension::getClassNames()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L634-L636
- [ ] Replace `mysqli_stmt_init()` / `mysqli::stmt_init()` with `mysqli_prepare()` / `mysqli::prepare()`, and pass `$query` to the `mysqli_stmt` constructor (as the deprecation message and the RFC say). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L607-L610 https://wiki.php.net/rfc/deprecations_php_8_6#deprecate_mysqlistmt_init
- [ ] Remove calls to `mysqli_get_charset()` / `mysqli::get_charset()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L605-L606

Objects passed where an array is expected:

- [ ] Call `get_object_vars()` before passing an object as `$data` to `http_build_query()`, and convert object values inside `$data` as well. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L670-L674
- [ ] Call `get_object_vars()` before passing an object to `array_walk()` or `array_walk_recursive()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L667-L669
- [ ] Call `get_object_vars()` before passing an object as the options of `deflate_init()` or `inflate_init()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L696-L698
- [ ] Call `get_object_vars()` before passing an object as parameters of the `zlib.deflate` / `zlib.inflate` stream filters. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L693-L695
- [ ] Call `get_object_vars()` before passing an object as parameters of the `bzip2.compress` / `bzip2.decompress` stream filters. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L588-L590
- [ ] Stop passing objects to `mb_convert_variables()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L601-L602

Classes and methods:

- [ ] Remove returned values from `__construct()` and `__destruct()` (`return;` without a value stays legal). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L564-L565
- [ ] Remove `yield` from `__construct()` and `__destruct()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L566-L567
- [ ] Change `__debugInfo()` return types of `?array` / `array|null` to `array`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L562-L563
- [ ] Rename class constants called `namespace`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L558-L559
- [ ] Add `create_sid()` and `validateId()` to objects passed to `session_set_save_handler()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L624-L626
- [ ] Add `create_sid()` and `validateId()` to every class that implements `SessionHandlerInterface` (this one is reported as a warning, not as `E_DEPRECATED`). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L627-L631
- [ ] Replace the `SplFileObject` CSV methods `fgetcsv()`, `fputcsv()`, `setCsvControl()` and `getCsvControl()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L652-L657
- [ ] Replace the `ArrayIterator` methods `getFlags()`, `setFlags()`, `asort()`, `ksort()`, `uasort()`, `uksort()`, `natsort()`, `natcasesort()`, `serialize()` and `unserialize()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L640-L651
- [ ] For instance properties, pass an instance of the declaring class or its subclass as the target object to `ReflectionProperty::setValue()`. Static-property writes may continue to use `setValue(null, $value)`; see the executed example in `deprecations.md`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L613-L615
- [ ] Pass only instances of the declaring class to `ReflectionProperty::setRawValue()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L616-L618
- [ ] Pass `null` instead of an object to `ReflectionMethod::invoke()` and `ReflectionMethod::invokeArgs()` for static methods (suggested; the source names no replacement). https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L619-L621

Language constructs, names and operators:

- [ ] Remove `return` statements from `finally` blocks. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L560-L561
- [ ] Stop calling `is_a()` or `is_subclass_of()` with a string first argument and `$allow_string` set to `false`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L582-L585
- [ ] Rename classes, interfaces, traits, enums, functions and constants called `let` or `is`, and stop using these names as `class_alias()` aliases or `use` aliases. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L570-L575
- [ ] Rename constants called `_`, and stop using `_` as a `use` alias for a class or constant. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L576-L579
- [ ] Rename functions called `readonly`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L568-L569
- [ ] Reduce `php://filter` URLs to at most 16 filters, or set the `filter.max_filter_count` stream context option, or attach the filters with `stream_filter_append()`. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L663-L666
- [ ] Review float right operands of `<<`, `>>` and `**` on `GMP` objects for lossy implicit conversion to `int`; validate them or convert explicitly when truncation is intended. In-range `GMP` right operands remain supported. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L593-L595

## Verification

- [ ] Run the application's test suite on PHP 8.6.0 with `error_reporting=E_ALL`.
- [ ] Check the error log for `Deprecated` entries and match each one against `deprecations.md`.
- [ ] Check the error log for the warning `Class <name> implementing SessionHandlerInterface is missing the create_sid() method which will be required in PHP 9.0` (and the same for `validateId()`), which is not reported as a deprecation. https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L627-L631
