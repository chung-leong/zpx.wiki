Top-level functions are declared in `Extension.zig`. Functions must be public and their name must 
begin with "call ". You have to use the `@"..."` escape sequence to place a space inside an 
identifier. The special syntax makes it clear which functions should be made available to PHP code 
and which aren't. In the following example, only `foobar()` can be used in PHP:

```zig
const php = @import("php/root.zig");

pub fn foo(_: *@This()) void {
    php.print("foo\n", .{});
}

pub fn bar(_: *@This()) void {
    php.print("bar\n", .{});
}

pub fn @"call foobar"(_: *@This()) void {
    php.print("foobar\n", .{});
}
```

Four other special prefixes are used by ZPX: `@"get ..."`, `@"set ..."`, `@"use ..."` and 
`@"export ..."`.

## Namespace

The name given to `@"export ..."` may include a namespace:

```zig
const php = @import("php/root.zig");

pub fn @"call somewhere\\out\\there\\foobar"(_: *@This()) void {
    php.print("foobar\n", .{});
}
```
```php
<?php

use function somewhere\out\there\foobar;

foobar();
```
```
foobar
```

## Self pointer

Functions meant for PHP must have `self` as its first argument even if it goes unused.
This pointer points to an instance of `Extension`, holding the extension's settings:

```zig
const php = @import("php/root.zig");
const getter = php.IniEntry.getter;
const setter = php.IniEntry.setter;

pub fn @"call greet"(self: *@This(), args: struct {
    name: []const u8,
}) !void {
    php.print("{s}, {s}!\n", .{ self.greeting, args.name });
}

pub const @"get greeting" = getter(@This(), .greeting);
pub const @"set greeting" = setter(@This(), .greeting);

greeting: []const u8 = "Hello",
```
```php
<?php

ini_set("function_self.greeting", "Cześć");
greet("Agnieszko");

?>
```
```
Cześć, Agnieszko!
```

On the other hand, the argument struct can be omitted if the function does not accept arguments.

---
[Receiving arguments](Receiving-arguments) |
[Defining class methods](Defining-custom-classes#methods)
