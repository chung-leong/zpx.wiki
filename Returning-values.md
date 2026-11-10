Replace the code in `src/Extension.zig`, with the following:

```zig
const std = @import("std");
const CityHash64 = std.hash.cityhash.CityHash64;

const php = @import("php/root.zig");

pub fn @"call city_hash"(_: *@This(), args: struct {
    data: []const u8,
}) !*u64 {
    return CityHash64.hash(args.data);
}
```

Create `test.php`:

```php
<?php

echo city_hash("Hello world!"), "\n";

?>
```

And run it:

```
php -d extension=extensions/8.5/php_city_hash.so test.php
```
```
8483183195033020432
```

Here, we're simply using a function built into Zig's standard library to calculate the hash.
The result is a 64-bit unsigned number. Since we most often use the hexdecimal representation of 
hashes, a function that returns a string would be more ergonomic. 

Strings introduce added complications because they're variable-length. Their creation requires
memory allocation. We have to be mindful of memory ownership therefore. Zig-php-ext follows the 
standard approach in Zig: unless a function receives an allocator from the caller, it should not
assume memory will get freed by the caller.

The following code will result in a memory leak:

```zig
const std = @import("std");
const CityHash64 = std.hash.cityhash.CityHash64;

const php = @import("php/root.zig");

pub fn @"call city_hash"(_: *@This(), args: struct {
    data: []const u8,
}) ![]const u8 {
    const hash = CityHash64.hash(args.data);
    return std.fmt.allocPrint(php.allocator, "{x}", .{hash});
}
```

For this situation, we need to return a PHP string instead:

```zig
const std = @import("std");
const CityHash64 = std.hash.cityhash.CityHash64;

const php = @import("php/root.zig");

pub fn @"call city_hash"(_: *@This(), args: struct {
    data: []const u8,
}) *php.String {
    const hash = CityHash64.hash(args.data);
    return .allocPrint("{x}", .{hash});
}
```

Strings, arrays, and objects in PHP are reference-counted. Here, a string with refcount = 1 
gets returned to PHP. When PHP is done with it, it'll decrement the refcount to zero and the 
memory allocated for the string will be released.

With our new code we get the following output:

```
75ba522b8881a810
```

## Returning structs

When a function returns a struct, it gets converted to a `stdclass`:

```zig
pub fn @"call get"(_: *@This(), _: struct {}) !Avenger {
    return .{
        .superhero_name = "Captain America",
        .real_name = "Steve Rogers",
    };
}
```
```php
<?php

print_r(get());

?>
```
```
stdClass Object
(
    [real_name] => Steve Rogers
    [superhero_name] => Captain America
    [power] => 4
)
```

You can also return an array of structs:

```zig
pub fn @"call get_two"(_: *@This(), _: struct {}) ![2]Avenger {
    return .{
        .{
            .superhero_name = "Captain America",
            .real_name = "Steve Rogers",
        },
        .{
            .superhero_name = "Ironman",
            .real_name = "Tony Stark",
            .power = .tech,
        },
    };
}
```
```php
<?php

print_r(get_two());

?>
```
```
Array
(
    [0] => stdClass Object
        (
            [real_name] => Steve Rogers
            [superhero_name] => Captain America
            [power] => 4
        )

    [1] => stdClass Object
        (
            [real_name] => Tony Stark
            [superhero_name] => Ironman
            [power] => 0
        )

)
```

If the array is variable-length, you'll need to create a PHP array manually and return that:

```zig
pub fn @"call get_multiple"(_: *@This(), args: struct {
    count: usize,
}) !*php.Array {
    const array: *php.Array = .create();
    for (0..args.count) |_| {
        array.append(.fromAny(.{
            .superhero_name = "Multiple Man",
            .real_name = "Jamie Madrox",
        }));
    }
    return array;
}
```
```php
<?php

print_r(get_multiple(5));

?>
```
```
Array
(
    [0] => stdClass Object
        (
            [superhero_name] => Multiple Man
            [real_name] => Jamie Madrox
        )

    [1] => stdClass Object
        (
            [superhero_name] => Multiple Man
            [real_name] => Jamie Madrox
        )

    [2] => stdClass Object
        (
            [superhero_name] => Multiple Man
            [real_name] => Jamie Madrox
        )

    [3] => stdClass Object
        (
            [superhero_name] => Multiple Man
            [real_name] => Jamie Madrox
        )

    [4] => stdClass Object
        (
            [superhero_name] => Multiple Man
            [real_name] => Jamie Madrox
        )

)
```

The custom struct is stored within a PHP object. You can obtain a pointer to the container object 
using `Object.fromCustom()`:

```zig
pub fn @"call same"(_: *@This(), args: struct {
    avenger: *Avenger,
}) *php.Object {
    const object = php.Object.fromCustom(args.avenger);
    return object.retain();
}
```
```php
$ironman = new Avenger("Ironman", "Tony Stark", "tech");
debug_zval_dump(same($ironman));
debug_zval_dump(same($ironman));
```
```
object(marvel\Avenger)#5 (3) refcount(2){
  ["real_name"]=>
  string(7) "Ironman" refcount(1)
  ["superhero_name"]=>
  string(10) "Tony Stark" refcount(1)
  ["power"]=>
  string(4) "tech" interned
}
object(marvel\Avenger)#5 (3) refcount(2){
  ["real_name"]=>
  string(7) "Ironman" refcount(1)
  ["superhero_name"]=>
  string(10) "Tony Stark" refcount(1)
  ["power"]=>
  string(4) "tech" interned
}
```

The function uses [@fieldParentPtr()](https://ziglang.org/documentation/0.17.0/#fieldParentPtr) to
obtain a pointer to the container.

`Object.retain()` bumps the refcount up by one and returns the object. We have to call it here 
since we're creating a new reference to the object by returning it.

Use `Object.createCustom()` to create new instances of the custom class:

```zig
pub fn @"call make_worthy"(_: *@This(), args: struct {
    real_name: []const u8,
}) !*php.Object {
    const avenger: Avenger = .{
        .superhero_name = try php.allocator.dupe(u8, "Thor"),
        .real_name = try php.allocator.dupe(u8, args.real_name),
        .power = .alien,
    };
    return .createCustom(Avenger, avenger);
}
```
```php
<?php

$joe = make_worthy("Random Joe");
print_r($joe);

?>
```
```
marvel\Avenger Object
(
    [real_name] => Random Joe
    [superhero_name] => Thor
    [power] => alien
)
```