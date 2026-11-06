Another way of doing optional arguments is with named arguments. Zig-php-ext passes extra named 
arguments (i.e. arguments whose names do not match those of the function's declared arguments)
as an associative array to the function handler as its final argument. This array can be used to
initialize a struct:

```zig
const std = @import("std");
const CityHash64 = std.hash.cityhash.CityHash64;

const php = @import("php/root.zig");

const Options = struct {
    seed: ?u64 = null,
    uppercase: bool = false,
};

pub fn @"call city_hash"(_: *@This(), args: struct {
    data: []const u8,
    options: Options = .{},
}) *php.String {
    const hash = if (args.options.seed) |seed|
        CityHash64.hashWithSeed(args.data, seed)
    else
        CityHash64.hash(args.data);
    return switch (args.options.uppercase) {
        true => .allocPrint("{X}", .{hash}),
        false => .allocPrint("{x}", .{hash}),
    };
}
```
```php
<?php

echo city_hash("Hello world!"), "\n";
echo city_hash("Hello world!", uppercase: true), "\n";

?>
```
```
75ba522b8881a810
75BA522B8881A810
```

This technique is useful in situations where the number of optional arguments is large.