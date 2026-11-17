In this exercise we're going to build a PHP extension that lets you compress and decompress data
using the [zstd algorithm](https://en.wikipedia.org/wiki/Zstd). The process should takes less 
than ten minute. Let's get started!

## Installing the Zig compiler

The easy way is using the [Zig Version Manager](https://www.zvm.app/). Simply run the install 
script in a terminal:

**Linux & macOS:**
```sh
curl https://www.zvm.app/install.sh | bash
```

**Windows:**
```ps1
irm https://www.zvm.app/install.ps1 | iex
```

When it finishes, install Zig 0.17.1:

```sh
zvm install 0.17.1
```

## Downloading ZPX

Go to this project's [release page](https://github.com/chung-leong/zpx/releases) and 
download the zip file `zpx-0.17.1`. Extract the directory stored inside and rename it to
`zig-zstd`. It contains the following:

```
⚙️ build
📄 build.extra.zig
📄 build.php
📄 build.zig
📄 CHANGELOG.md
📄 composer.json
📄 composer.zig
📄 LICENSE
⚙️ package
📄 package.php
📁 src
📁 vendor
```

Open `composer.json` and change the name of the extension to `zig-zstd`:

```json
{
    "name": "rwiggum/zig-zstd",
    "description": "Zstd compression extension",
    "version": "0.17.0"
}
```

## Installing zstd.zig

For the extension's main functionalities we're going to rely on 
[zstd.zig](https://github.com/muhammad-fiaz/zstd.zig/tree/0.0.5), a module by Muhammad Fiaz. Run 
the following command at the root of `zig-zstd`:

```sh
zig fetch --save https://github.com/muhammad-fiaz/zstd.zig/archive/refs/tags/0.0.5.zip
```

The URL was obtained by switching to the `0.0.5` tag in the GitHub page and copying the 
"Download ZIP" link in the green **Code** button.

Then open `build.extra.zig` and add the newly installed module to the list of imports:

```zig
const std = @import("std");

pub fn getImports(b: *std.Build, args: anytype) []const std.Build.Module.Import {
    const zstd_dep = b.dependency("zstd", .{
        .target = args.target,
        .optimize = args.optimize,
    });
    return &.{
        .{ .name = "zstd", .module = zstd_dep.module("zstd") },
    };
}
```

## Creating the extension

Open `src/Extension.zig` and replace the placeholder code with the following:

```zig
const std = @import("std");
const zstd = @import("zstd");
const php = @import("php/root.zig");

pub fn @"call zig\\zstd\\compress"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    data: []const u8,
}) ![]const u8 {
    return try zstd.compress(allocator, args.data);
}

pub fn @"call zig\\zstd\\decompress"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    data: []const u8,
}) ![]const u8 {
    return try zstd.decompress(allocator, args.data);
}
```

So we have two functions with funny-looking names. The `@"..."` syntax in Zig allows us to put
normally illegal characters inside an identifier. The `call` prefix is used to indicate that these
functions are meant for PHP.

The first argument is a pointer to the extension struct, where an extension's settings are 
normally stored. We aren't using any, hence `_` as a variable name. 

The second argument is a memory allocator. We use it to allocate memory to be returned to the 
caller.

The third argument is a struct holding arguments from PHP. We only have one in both functions. The
Zig type `[]const u8` corresponds to a string in PHP.

Anyway, let us build the extension. In the terminal, simply run `./build`. If you're on Windows 
and not using Git Bash, run `php build.php` on the command line instead.

You should see the following when it's done:

```
Building extension at optimization level "ReleaseSmall" for PHP 8.5 (linux/x86_64)
Downloading https://downloads.php.net/~windows/releases/php-devel-pack-8.5.12-1-nts-Win32-vs17-x64.zip
Created 1 dynamic-linked library:

extensions/8.5/php_zig_zstd.so
```

## Testing the extension

Time to test the binary produced by the Zig compiler. First create `test.php`:

```php
<?php

use function zig\zstd\compress;
use function zig\zstd\decompress;

$data = str_repeat("This is a test\n", 100);
$compressed = compress($data);
$decompressed = decompress($compressed);
var_dump($data === $decompressed);
$before = strlen($data);
$after = strlen($compressed);
echo "$before -> $after\n";
```

Then run it with the extension loaded:

```sh
php -d extension=extensions/8.5/php_zig_zstd.so test.php
```
```
bool(true)
1500 -> 36
```

Okay, the round-trip test passed. Let us check the error response. Add the follow line at the 
bottom of `test.php`:

```php
decompress("This is garbage");
```
```
PHP Fatal error:  Uncaught Exception: prefix unknown in /home/cleong/Desktop/zig-zstd/test.php:14
Stack trace:
#0 /home/rwiggum/Desktop/zig-zstd/test.php(13): zig\zstd\decompress('This is garbage')
#1 {main}
  thrown in /home/rwiggum/Desktop/zig-zstd/test.php on line 13
```

We got an exception as expected. Let us now check it using a web browser. First, create `info.php`:

```php
<?php

header('Content-Encoding: zstd');
ob_start(function($data) {
    return zig\zstd\compress($data);
});
phpinfo();
ob_end_flush();
```

Then launch the dev server:

```sh
php -d extension=extensions/8.5/php_zig_zstd.so -S localhost:8080
```

The info page should look fine in the browser.

## Building for other platforms

Run `./build menu` to activate the build menu. Open the "Operation System" sub-menu and check all
the checkboxes:

![menu > OS](img/build-menu-os.png)

Note: On Windows, the menu only works in Git Bash

Go back and select "Build".

After a minute or so you should have the binaries for Windows, macOS, and Linux (on both x86 and
ARM).

## Packaging the source code

Simply run `./package`:

```
Saved php-zig-zstd-0.17.0.zip (718 kb)
```

Now your extension is ready to be shared.

## Providing options

So far we have gone with the simplest solution. We're only using zstd.zig's "One-shot" functions. 
We know from the project's GitHub page that the module provides 
[advanced options](https://github.com/muhammad-fiaz/zstd.zig/tree/0.0.5#advanced-options). Let us
allow our users to use some of these when compressing data.

Go back to `Extension.zig` and change `compress()`:

```zig
pub fn @"call zig\\zstd\\compress"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    data: []const u8,
    options: struct {
        level: i32 = 3,
        strategy: zstd.Strategy = .fast,
        checksum: bool = false,
    } = .{},
}) ![]const u8 {
    return try zstd.compressWithOptions(allocator, args.data, .{
        .level = args.options.level,
        .strategy = args.options.strategy,
        .checksum = args.options.checksum,
    });
}
```

We have added a struct to the argument list. It has a default value so users aren't required
to provide any of the parameters. 

`Strategy` is an enum. We want to make it available in PHP so the user can obtain a list 
programmatically:

```zig
pub const @"export zig\\zstd\\Strategy" = php.Enum.Custom(zstd.Strategy);
```

A call to `Strategy::cases()` yields the following:

```
Array
(
    [0] => zstd\Strategy Enum:int
        (
            [name] => fast
            [value] => 1
        )

    [1] => zstd\Strategy Enum:int
        (
            [name] => dfast
            [value] => 2
        )

    [2] => zstd\Strategy Enum:int
        (
            [name] => greedy
            [value] => 3
        )

    [3] => zstd\Strategy Enum:int
        (
            [name] => lazy
            [value] => 4
        )

    [4] => zstd\Strategy Enum:int
        (
            [name] => lazy2
            [value] => 5
        )

    [5] => zstd\Strategy Enum:int
        (
            [name] => btlazy2
            [value] => 6
        )

    [6] => zstd\Strategy Enum:int
        (
            [name] => btopt
            [value] => 7
        )

    [7] => zstd\Strategy Enum:int
        (
            [name] => btultra
            [value] => 8
        )

    [8] => zstd\Strategy Enum:int
        (
            [name] => btultra2
            [value] => 9
        )
)
```

Since `options` is the last argument, we can use named arguments to set its fields:

```php
<?

use zig\zstd\Strategy;
use function zig\zstd\compress;

$compressed = compress($data, strategy: Strategy::btultra);
```

## Conclusion

Well, that's it! I hope you managed to follow the code with no problem. There really wasn't a 
whole lot of code. Zstd.zig is doing all the heavy lifting while ZPX provides most of the 
plumbing. Thanks to the framework, the process of creating a PHP extension is nearly "plug and 
play".

So gone are the days of waiting for someone else to write an extension. Now you can do it 
yourself. You don't have to a Zig expert. Just ask your favorite AI what's the best solution 
for a given problem then tell it to generate a usage example. Within a few hours you'll have 
a working extension--and an impressive new item on your resume.
