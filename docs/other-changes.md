# PHP 8.6.0 SAPI, INI, Windows, performance and other changes

Applies to PHP 8.6.0. Verified against the php-src tag php-8.6.0.

This page covers five sections of the PHP 8.6.0 `UPGRADING` file in full: "Changes in SAPI modules", "Changes to INI File Handling", "Windows Support", "Other Changes" and "Performance Improvements". Every `Source:` link points at the exact lines of `UPGRADING` in the `php-8.6.0` tag. Each example was run on PHP 8.6.0 (CLI, Linux x86-64) and the output block is copied from that run. One example also shows its output on PHP 8.5.13, labelled as such. The performance section reports what `UPGRADING` states and contains no measurements.

## Changes in SAPI modules

### CLI built-in development server accepts the HTTP QUERY method

The built-in development server (`php -S`) now accepts requests that use the HTTP `QUERY` method, instead of answering them with `501 Not Implemented`. The request reaches the script like any other method: `$_SERVER['REQUEST_METHOD']` is `QUERY` and the request body is readable from `php://input`.

At the tag `QUERY` is part of the method table of the server's HTTP parser ([sapi/cli/php_http_parser.c L90](https://github.com/php/php-src/blob/php-8.6.0/sapi/cli/php_http_parser.c#L90-L90)), and the behaviour is covered by the test [sapi/cli/tests/php_cli_server_query_method.phpt](https://github.com/php/php-src/blob/php-8.6.0/sapi/cli/tests/php_cli_server_query_method.phpt).

The example starts the built-in server on the loopback interface with a temporary router script, sends one `QUERY` request with a body, and prints the status line, the response body and the names of the response headers. It uses no network beyond `127.0.0.1`:

```php
<?php
// Starts the built-in server on the loopback interface, sends one QUERY request, prints the reply.
$router = tempnam(sys_get_temp_dir(), 'router');
file_put_contents($router, '<?php echo $_SERVER["REQUEST_METHOD"], " body=", file_get_contents("php://input");');

$server = proc_open([PHP_BINARY, '-S', '127.0.0.1:18086', $router], [1 => ['pipe', 'w'], 2 => ['pipe', 'w']], $pipes);

$socket = false;
for ($i = 0; $i < 50 && $socket === false; $i++) {
    usleep(100000);
    $socket = @fsockopen('127.0.0.1', 18086);
}

fwrite($socket, "QUERY /search HTTP/1.1\r\nHost: example.test\r\nContent-Type: text/plain\r\nContent-Length: 5\r\nConnection: close\r\n\r\nq=php");
$response = stream_get_contents($socket);
fclose($socket);

proc_terminate($server);
unlink($router);

[$head, $body] = explode("\r\n\r\n", $response, 2);
$headers = explode("\r\n", $head);

echo $headers[0], "\n";
echo $body, "\n";
echo 'Response header names: ', implode(', ', array_map(fn ($line) => strtok($line, ':'), array_slice($headers, 1))), "\n";
```

```text
HTTP/1.1 200 OK
QUERY body=q=php
Response header names: Date, Connection, X-Powered-By, Content-type
```

PHP 8.5.13 answers the same request with `501 Not Implemented`, and its response still carries a `Host` header (see the next section).

Output of the same script on PHP 8.5.13:

```text
HTTP/1.1 501 Not Implemented
<!doctype html><html><head><meta name="viewport" content="width=device-width, initial-scale=1"><title>501 Not Implemented</title><style>
body { background-color: #fcfcfc; color: #333333; margin: 0; padding:0; }
h1 { font-size: 1.5em; font-weight: normal; background-color: #9999cc; min-height:2em; line-height:2em; border-bottom: 1px inset black; margin: 0; }
h1, p { padding-left: 10px; }
code.url { background-color: #eeeeee; font-family:monospace; padding:0 2px;}
</style>
</head><body><h1>Not Implemented</h1><p>Request method not supported.</p></body></html>
Response header names: Host, Date, Connection, X-Powered-By, Content-Type, Content-Length
```

Source: [UPGRADING L548-L549](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L548-L549)

### CLI built-in development server no longer reflects the Host header

The built-in development server no longer reflects the `Host` header from requests.

In the example of the previous section the request carries `Host: example.test`. The response of PHP 8.6.0 contains the headers `Date`, `Connection`, `X-Powered-By` and `Content-type`, and no `Host` header. The response of PHP 8.5.13 to the same request starts its header list with `Host`: the PHP 8.5.13 output of that example ends with `Response header names: Host, Date, Connection, X-Powered-By, Content-Type, Content-Length`. Clients and tests that expected a `Host` header in responses of the development server must not rely on it.

Source: [UPGRADING L550-L551](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L550-L551)

## Changes to INI file handling

Summary of the directives named in this section of `UPGRADING`:

| Directive | Change in PHP 8.6.0 | Old default | New default |
| --- | --- | --- | --- |
| `error_include_args` | New directive | did not exist | `0` (off) |
| `mbstring.detect_order` | Runtime changes with `ini_set()` now take effect | not stated in UPGRADING | not stated in UPGRADING |
| `mysqli.default_port` | Value is validated (0 to 65535 inclusive) | not stated in UPGRADING | not stated in UPGRADING |
| `opcache.jit_debug` | Accepts the new flag `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC` | not stated in UPGRADING | not stated in UPGRADING |

`UPGRADING` states a default only for `error_include_args`. The defaults of three session directives also changed in PHP 8.6.0; `UPGRADING` lists them under the backward incompatible changes, and they are repeated at the end of this section.

### error_include_args INI directive

`error_include_args` is a new INI option that makes the display of function arguments in errors consistent. It is off by default.

- With the option on, an error raised by a function shows all parameters as they were actually passed to that function.
- The display uses the same infrastructure as stack traces: parameters marked as sensitive are not displayed, and strings are truncated according to `zend.exception_string_param_max_len`.
- Previously, some functions showed a parameter in the error, and which one was up to each call to the internal error function.

Facts from the source at the tag:

- The directive is registered as a boolean with the default `"0"` and can be changed anywhere (`PHP_INI_ALL`), including with `ini_set()` ([main/main.c L830](https://github.com/php/php-src/blob/php-8.6.0/main/main.c#L830-L830)).
- When it is off, nothing is printed between the parentheses that follow the function name in the message; when it is on, the argument list of the current call is printed there ([main/main.c L1158-L1166](https://github.com/php/php-src/blob/php-8.6.0/main/main.c#L1158-L1166)).
- `php.ini-development` and `php.ini-production` ship the line `;error_include_args = Off`, commented out ([php.ini-development L614-L618](https://github.com/php/php-src/blob/php-8.6.0/php.ini-development#L614-L618)).
- The internal functions `php_error_docref1()` and `php_error_docref2()`, which let a call site choose the text shown between the parentheses, have been removed in favour of this option ([UPGRADING.INTERNALS L96-L98](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING.INTERNALS#L96-L98)).

The built-in default, read with `ini_get()` and with the `builtin_default_value` element of `ini_get_all()`:

```php
<?php
$all = ini_get_all(null, true);

foreach (['error_include_args', 'opcache.jit_debug'] as $name) {
    printf("%-20s builtin default: %-4s current: %-4s changeable at runtime: %s\n",
        $name,
        var_export($all[$name]['builtin_default_value'], true),
        var_export(ini_get($name), true),
        $all[$name]['access'] & INI_USER ? 'yes' : 'no');
}
```

```text
error_include_args   builtin default: '0'  current: '0'  changeable at runtime: yes
opcache.jit_debug    builtin default: '0'  current: '0'  changeable at runtime: yes
```

The effect on messages. The first two warnings are produced with the default setting, the last two after turning the option on. `'/missing/direct...'` shows the truncation of long strings, and the password argument of `password_hash()`, which is a sensitive parameter, appears as `Object(SensitiveParameterValue)`:

```php
<?php
var_dump(ini_get('error_include_args'));

$options = ['salt' => str_repeat('a', 22), 'cost' => 4];

// Default (off): no arguments between the parentheses.
file_get_contents('/missing/directory/file.txt');
password_hash('secret', PASSWORD_BCRYPT, $options);

// On: the arguments that were actually passed are shown.
ini_set('error_include_args', '1');
file_get_contents('/missing/directory/file.txt');
password_hash('secret', PASSWORD_BCRYPT, $options);
```

```text
string(1) "0"

Warning: file_get_contents(): Failed to open stream: No such file or directory in Standard input code on line 7

Warning: password_hash(): The "salt" option has been ignored, since providing a custom salt is no longer supported in Standard input code on line 8

Warning: file_get_contents('/missing/direct...'): Failed to open stream: No such file or directory in Standard input code on line 12

Warning: password_hash(Object(SensitiveParameterValue), '2y', Array): The "salt" option has been ignored, since providing a custom salt is no longer supported in Standard input code on line 13
```

The RFC put the default value of the option to a separate vote. The released default is off, as stated by `UPGRADING` and by the source above.

Source: [UPGRADING L1067-L1074](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1067-L1074), [RFC: Display Function Arguments in Errors](https://wiki.php.net/rfc/display_error_function_args)

### mbstring.detect_order changes at runtime now take effect

The `mbstring.detect_order` INI directive now updates the internal detection order when it is changed at runtime with `ini_set()`. Previously, runtime changes with `ini_set()` did not take effect for `mb_detect_order()`. Setting the directive to `NULL` or an empty string at runtime now leaves the previously configured detection order unchanged.

`UPGRADING` states no default for this directive and reports no change of default. At the tag it is registered without a default value and can be changed anywhere (`PHP_INI_ALL`) ([ext/mbstring/mbstring.c L944](https://github.com/php/php-src/blob/php-8.6.0/ext/mbstring/mbstring.c#L944-L944)).

The example needs the mbstring extension. The first line is the detection order of a build without a configured `mbstring.detect_order`; the second shows the runtime change taking effect; the third shows that an empty string leaves the order unchanged:

```php
<?php
echo implode(', ', mb_detect_order()), "\n";

ini_set('mbstring.detect_order', 'UTF-8, SJIS, EUC-JP');
echo implode(', ', mb_detect_order()), "\n";

// An empty string leaves the configured detection order unchanged.
ini_set('mbstring.detect_order', '');
echo implode(', ', mb_detect_order()), "\n";
```

```text
ASCII, UTF-8
UTF-8, SJIS, EUC-JP
UTF-8, SJIS, EUC-JP
```

Source: [UPGRADING L1077-L1081](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1077-L1081)

### mysqli.default_port validates its value

`mysqli.default_port` now checks the validity of its value, which should be between 0 and 65535 inclusive.

`UPGRADING` reports no change of default. At the tag the directive is registered with the default `"3306"`, and its update handler rejects values below 0 or above `USHRT_MAX` ([ext/mysqli/mysqli.c L417-L439](https://github.com/php/php-src/blob/php-8.6.0/ext/mysqli/mysqli.c#L417-L439)).

The example needs the mysqli extension and contacts no server. `ini_set()` returns `false` for the rejected values `65536` and `-1` and the directive keeps its value; `65535` is accepted (`ini_set()` returns the old value):

```php
<?php
var_dump(ini_get('mysqli.default_port'));

var_dump(ini_set('mysqli.default_port', '65536'));
var_dump(ini_set('mysqli.default_port', '-1'));
var_dump(ini_get('mysqli.default_port'));

var_dump(ini_set('mysqli.default_port', '65535'));
var_dump(ini_get('mysqli.default_port'));
```

```text
string(4) "3306"
bool(false)
bool(false)
string(4) "3306"
string(4) "3306"
string(5) "65535"
```

Source: [UPGRADING L1084-L1085](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1084-L1085)

### opcache.jit_debug flag ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC

`opcache.jit_debug` accepts a new flag, `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC`. When it is used along with `ZEND_JIT_DEBUG_TRACE_EXIT_INFO`, the source of exit points is printed in the exit info output, in debug builds.

`opcache.jit_debug` is a bit mask. At the tag `ZEND_JIT_DEBUG_TRACE_EXIT_INFO` is defined as `(1<<20)` and `ZEND_JIT_DEBUG_TRACE_EXIT_INFO_SRC` as `(1<<21)` ([ext/opcache/jit/zend_jit.h L80-L81](https://github.com/php/php-src/blob/php-8.6.0/ext/opcache/jit/zend_jit.h#L80-L81)). `UPGRADING` reports no change of default; the built-in default `0` is shown in the output of the first example under "error_include_args INI directive" above.

No example of the flag's output is given: it is printed only by debug builds.

Source: [UPGRADING L1088-L1090](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1088-L1090)

### Session INI defaults: session.use_strict_mode, session.cookie_httponly and session.cookie_samesite

These three default changes are not part of the INI section of `UPGRADING`; it lists them under the backward incompatible changes of the Session extension. They are repeated here because they are INI default changes. The full description, including the effect on custom session handlers, is in `backward-incompatible-changes.md`.

| Directive | Old default | New default |
| --- | --- | --- |
| `session.use_strict_mode` | `0` | `1` |
| `session.cookie_httponly` | `0` | `1` |
| `session.cookie_samesite` | unset | `"Lax"` |

The new defaults at the tag are in [ext/session/session.c L996-L1000](https://github.com/php/php-src/blob/php-8.6.0/ext/session/session.c#L996-L1000). Confirmed on PHP 8.6.0 running without a php.ini file:

```php
<?php
$all = ini_get_all('session', true);

foreach (['session.use_strict_mode', 'session.cookie_httponly', 'session.cookie_samesite'] as $name) {
    printf("%-26s builtin default: %-6s current: %s\n",
        $name,
        var_export($all[$name]['builtin_default_value'], true),
        var_export(ini_get($name), true));
}
```

```text
session.use_strict_mode    builtin default: '1'    current: '1'
session.cookie_httponly    builtin default: '1'    current: '1'
session.cookie_samesite    builtin default: 'Lax'  current: 'Lax'
```

Source: [UPGRADING L163-L180](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L163-L180), [RFC: Secure Session Configuration Defaults](https://wiki.php.net/rfc/session_security_defaults)

## Windows support

None of the entries in this section can be executed on a Linux build, so they have no examples.

### Official Windows builds use Visual Studio 2026 (VS18)

The official Windows builds of PHP 8.6 now use Visual Studio 2026 (VS18).

Source: [UPGRADING L1097](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1097-L1097)

### libxml2 2.15.3 in official Windows builds: DOMDocument::$documentURI holds a native path

The libxml2 library used by the official Windows builds has been upgraded to version 2.15.3. As a result, `DOMDocument::$documentURI` for documents loaded from a local file now contains a native filesystem path instead of a file URI. Code on Windows that parses `$documentURI` as a `file:` URI must handle a plain path.

Source: [UPGRADING L1100-L1103](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1100-L1103)

### OpenSSL 4 in official Windows builds

The OpenSSL library used by the official Windows builds has been upgraded to OpenSSL 4.

Source: [UPGRADING L1106-L1107](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1106-L1107)

## Other changes

### Hard out-of-memory now calls abort() and exits with code 134

In case of a hard out-of-memory condition PHP now calls `abort()` instead of `exit(1)`. This changes the exit code to 134 and may create a core dump. Process supervisors and scripts that test for exit code 1 after an out-of-memory failure must be adjusted.

At the tag the handler prints `Out of memory` to standard error and then calls `abort()` ([Zend/zend_alloc.c L3403-L3407](https://github.com/php/php-src/blob/php-8.6.0/Zend/zend_alloc.c#L3403-L3407)). NEWS records the change as "abort() instead of exit() on hard OOM" ([NEWS L91](https://github.com/php/php-src/blob/php-8.6.0/NEWS#L91-L91)).

No example is given: the condition cannot be triggered deterministically from a script.

Source: [UPGRADING L1114-L1115](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1114-L1115)

### PHP_OS_FAMILY value AIX

The `PHP_OS_FAMILY` constant has the value `AIX` when PHP runs on AIX, or on IBM i via PASE. At the tag the value is selected at compile time when the `_AIX` macro is defined ([main/php.h L36-L51](https://github.com/php/php-src/blob/php-8.6.0/main/php.h#L36-L51)).

Source: [UPGRADING L1116-L1117](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1116-L1117)

## Performance improvements

This section repeats the statements of `UPGRADING`. No benchmark was run for this page.

### printf() with only %s and %d is compiled into string interpolation

A `printf()` call whose format uses only `%s` and `%d` is compiled into the equivalent string interpolation. This avoids the overhead of a function call and of repeatedly parsing the format string.

Source: [UPGRADING L1124-L1126](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1124-L1126)

### Arguments are passed more efficiently to known constructors

Arguments are now passed more efficiently to known constructors, for example when using `new self()`.

Source: [UPGRADING L1127-L1128](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1127-L1128)

### array_map() with a first-class callable or partial application is compiled into a foreach loop

An `array_map()` call that uses a first-class callable or a partial function application as its callback is compiled into the equivalent `foreach` loop. This avoids the creation of intermediate Closures and the overhead of calling userland callbacks from internal functions, and gives the JIT better insight.

Source: [UPGRADING L1129-L1133](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1129-L1133)

### TAILCALL VM performance

The performance of the TAILCALL VM has been improved.

Source: [UPGRADING L1134](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1134-L1134)

### TAILCALL VM enabled on Windows with Clang 19 or later on x86_64

The TAILCALL VM is now enabled on Windows when PHP is compiled with Clang >= 19 on x86_64.

Source: [UPGRADING L1135-L1136](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1135-L1136)

### ZTS build performance

The performance of ZTS (thread-safe) builds has been improved.

Source: [UPGRADING L1137](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1137-L1137)

### Stateless closure cache

A stateless closure cache has been added. The RFC defines stateless closures as those that are static, do not capture any variables and do not declare any static variables, and states that they are cached between uses.

The cache is observable: on PHP 8.6.0 evaluating the same stateless closure expression twice yields the same object, while a closure that captures a variable is a new object each time. Code that compares such closures by identity, or uses them as keys of a `WeakMap` or `SplObjectStorage`, sees one object where earlier versions created several.

```php
<?php
function stateless(): Closure
{
    return static function () {};
}

function capturing(int $value): Closure
{
    return static function () use ($value) {};
}

// A static closure that captures nothing and declares no static variables is cached.
var_dump(stateless() === stateless());

// A closure that captures a variable is a new object on every call.
var_dump(capturing(1) === capturing(1));
```

```text
bool(true)
bool(false)
```

Source: [UPGRADING L1138-L1139](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1138-L1139), [RFC: Closure optimizations](https://wiki.php.net/rfc/closure-optimizations#stateless_closure_caching)

### Deeply recursive code that allocates new VM stack pages

Deeply recursive code that causes the VM to allocate new stack pages should now be faster.

Source: [UPGRADING L1140-L1141](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1140-L1141)

### DOM performance improvements

- **`splitText()`.** Made faster and consumes less memory. Source: [UPGRADING L1144](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1144-L1144)

### GD performance improvements

- **`imagebmp()`, `imagewbmp()`, `imagegd()` and `imagegd2()`.** They now buffer output when writing to PHP streams, which `UPGRADING` describes as significantly improving performance when writing images to files. Source: [UPGRADING L1147-L1149](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1147-L1149)
- **`imagegrabscreen()` and `imagegrabwindow()`.** Improved performance on Windows. Source: [UPGRADING L1150-L1151](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1150-L1151)

### Intl performance improvements

- **`IntlCalendar::getAvailableLocales()` and `IntlDateFormatter::localtime()` / `datefmt_localtime()`.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1154-L1156](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1154-L1156)
- **`transliterator_list_ids()` and `resourcebundle_locales()`.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1157-L1158](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1157-L1158)
- **`IntlChar::enumCharTypes()`.** Callback invocation has been optimized. Source: [UPGRADING L1159](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1159-L1159)

### JSON performance improvements

- **Encoding arrays and objects.** The performance of encoding arrays and objects has been improved. Source: [UPGRADING L1162](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1162-L1162)
- **`json_encode()` with `JSON_PRETTY_PRINT`.** Improved performance of indentation generation. Source: [UPGRADING L1163-L1164](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1163-L1164)

### Mbstring performance improvements

- **`mb_str_pad()`.** Improved performance. Source: [UPGRADING L1167](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1167-L1167)

### Phar performance improvements

- **Phar directory iteration.** Reduced temporary allocations when iterating Phar directories. Source: [UPGRADING L1170](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1170-L1170)

### Standard performance improvements

- **`addcslashes()`.** Improved performance when generating octal escapes. Source: [UPGRADING L1173](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1173-L1173)
- **Sorting single-element arrays.** Improved performance. Source: [UPGRADING L1174](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1174-L1174)
- **`array_fill_keys()`.** Improved performance. Source: [UPGRADING L1175](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1175-L1175)
- **`array_intersect()`.** Improved performance. Source: [UPGRADING L1176](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1176-L1176)
- **`array_map()` with multiple arrays passed.** Improved performance. Source: [UPGRADING L1177](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1177-L1177)
- **`array_sum()` and `array_product()`.** Improved performance for integer-only arrays. Source: [UPGRADING L1178-L1179](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1178-L1179)
- **`array_unshift()`.** Improved performance. Source: [UPGRADING L1180](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1180-L1180)
- **`array_walk()`.** Improved performance. Source: [UPGRADING L1181](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1181-L1181)
- **`intval('+0b...', 2)` and `intval('0b...', 2)`.** Improved performance. Source: [UPGRADING L1182](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1182-L1182)
- **`pathinfo()`.** Improved performance when requesting a single component. Source: [UPGRADING L1183](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1183-L1183)
- **`str_split()`.** Improved performance. Source: [UPGRADING L1184](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1184-L1184)
- **`str_pad()`.** Improved performance. Source: [UPGRADING L1185](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1185-L1185)
- **`str_repeat()`.** Improved performance when the multiplier is 1. Source: [UPGRADING L1186](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1186-L1186)

### URI performance improvements

- **`Uri\WhatWg\Url::parse()`.** Improved performance when collecting validation errors, by pre-allocating the error array. Source: [UPGRADING L1189-L1190](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1189-L1190)
- **`Uri\Rfc3986\Uri` hosts and paths.** Reduced allocations when reading IPv6/IPvFuture hosts and paths. Source: [UPGRADING L1191-L1192](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1191-L1192)
- **Normalizing getters of `Uri\Rfc3986\Uri`.** Improved performance and memory consumption when using normalizing (non-raw) getters on already-normalized URIs. Source: [UPGRADING L1193-L1194](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1193-L1194)

### Zip performance improvements

- **`ZipArchive::addGlob()` and `ZipArchive::addPattern()`.** Improved by pre-allocating their returned arrays. Source: [UPGRADING L1197-L1198](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1197-L1198)
- **`ZipArchive::addFromString()`.** String copies are avoided. Source: [UPGRADING L1199](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING#L1199-L1199)
