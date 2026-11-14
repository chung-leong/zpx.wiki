

The following types cannot be returned.

* Many and C pointers
* Integer types larger than 64-bit
* "One" pointers pointing to 
* Union
* Error set

## Strings

You can return a static string just like you would a integer or a bool:

```zig
const php = @import("php/root.zig");

pub fn @"call get_string"(_: *@This()) ![]const u8 {
    return "Hello world";
}
```
```php
<?php

$string = get_string();
var_dump($string);
```
```
string(11) "Hello world"
```

On the other hand, special care has to be taken when the string being returned had to be allocated.
The following code causes a memory leak:

```zig
const php = @import("php/root.zig");

pub fn @"call get_string"(_: *@This(), args: struct {
    name: []const u8,
}) ![]const u8 {
    // *** DON'T DO THIS ***
    return php.allocator.print("Hello, {s}!", .{args.name});
}
```
```php
<?php

$string = get_string("Bob");
var_dump($string);
```
```
string(11) "Hello, Bob!"
[Fri Nov 13 18:02:51 2026]  Script:  '/home/rwiggum/zpx/test/retval-string-leak/test.php'
php/Allocator.zig(26) :  Freeing 0x00007155534630c0 (11 bytes), script=/home/rwiggum/zpx/test/retval-string-leak/test.php
=== Total 1 memory leaks detected ===
```

After creating the string from the `[]const u8` it received, ZPX was unaware that the memory needs
to be disposed of. So we end up with a leak.

To correctly return allocated memory, you function handler needs to ask for an allocator:

```zig
const std = @import("std");

const php = @import("php/root.zig");

pub fn @"call get_string"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    name: []const u8,
}) ![]const u8 {
    return allocator.print("Hello, {s}!", .{args.name});
}
```

The presence of the allocator in the argument list establishes who owns the allocated memory. 
Since it has come from an allocator provided by the caller, it belongs to the caller.

## Array

Fixed-length arrays (and vectors) can be returned just like scalars:

```zig
const php = @import("php/root.zig");

pub fn @"call get_array"(_: *@This()) [4]i32 {
    return .{ 10, 20, 30, 40 };
}
```
```php
<?php

$array = get_array();
print_r($array);
```
```
Array
(
    [0] => 10
    [1] => 20
    [2] => 30
    [3] => 40
)
```

Variable-length arrays (i.e. slice pointers), on the other hand, need an allocator:

```zig
const std = @import("std");

const php = @import("php/root.zig");

pub fn @"call get_array"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    len: usize,
}) ![]i32 {
    const items = try allocator.alloc(i32, args.len);
    for (0..args.len) |i| items[i] = @intCast((i + 1) * 10);
    return items;
}
```
```php
<?php

$array = get_array(5);
print_r($array);
```
```
Array
(
    [0] => 10
    [1] => 20
    [2] => 30
    [3] => 40
    [4] => 50
)
```

## Plain objects

ZPX deals with a struct in one of two ways. It'll first try to put the struct inside a custom 
object. If that's not possible because the class is unavailable, that is, `Class.Custom(T)` has 
not been exported, then ZPX will try to convert the struct to a `stdclass` object. The following
example shows the latter mechanism:

```zig
const php = @import("php/root.zig");

const Point = struct {
    x: f64,
    y: f64,
};

pub fn @"call get_point"(_: *@This()) !Point {
    return .{ .x = 123, .y = 456 };
}
```
```php
<?php

print_r(get_point());
```
```
stdClass Object
(
    [x] => 123
    [y] => 456
)
```

You can create an array of `stdclass` objects by returning a slice holding unexported structs:

```zig
const std = @import("std");

const php = @import("php/root.zig");

const Person = struct {
    name: []const u8,
    profession: []const u8,
};

pub fn @"call get_athletes"(_: *@This(), allocator: std.mem.Allocator) ![]Person {
    const persons = try allocator.alloc(Person, 3);
    persons[0] = .{
        .name = try allocator.dupe(u8, "Joe Montana"),
        .profession = try allocator.dupe(u8, "Football player"),
    };
    persons[1] = .{
        .name = try allocator.dupe(u8, "Joe DiMaggio"),
        .profession = try allocator.dupe(u8, "Baseball player"),
    };
    persons[2] = .{
        .name = try allocator.dupe(u8, "Joe Frazier"),
        .profession = try allocator.dupe(u8, "Boxer"),
    };
    return persons;
}
```
```php
<?php

print_r(get_athletes());
```
```
Array
(
    [0] => stdClass Object
        (
            [name] => Joe Montana
            [profession] => Football player
        )

    [1] => stdClass Object
        (
            [name] => Joe DiMaggio
            [profession] => Baseball player
        )

    [2] => stdClass Object
        (
            [name] => Joe Frazier
            [profession] => Boxer
        )

)
```

For this to work, all fields of the struct must be convertible to PHP values. Otherwise a panic 
would occur at runtime as in the following example:

```zig
const std = @import("std");

const php = @import("php/root.zig");

const Person = struct {
    name: [*c]const u8,
    profession: [*c]const u8,
};

pub fn @"call get_person"(_: *@This()) !Person {
    return .{ .name = "Norman Bates", .profession = "Hotel manager" };
}
```
```php
<?php

print_r(get_person());
```
```
panic: Struct has not been exported as a custom class and cannot be automatically converted to stdclass: Extension.Person
```

## Instances of custom classes

TODO

## Tuples

A tuple is like a fixed-length array except that its elements can be (and usually are) of 
different types. Returning one is how a function can return multiple values:

```zig
const php = @import("php/root.zig");

pub fn @"call get_pair"(_: *@This()) @Tuple(&.{ []const u8, i32 }) {
    return .{ "Hello world", 1234 };
}
```
```php
<?php

[ $string, $int ] = get_pair();
var_dump($string);
var_dump($int);
```
```
string(11) "Hello world"
int(1234)
```
