Replace the code in `src/extension.zig`, with the following:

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
