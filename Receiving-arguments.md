## Defining variadic functions

If you want to define a function that accepts any number of arguments, you have to add the special
`@"..."` field to the argument struct:

```zig
const php = @import("php/root.zig");

pub fn @"call list_arguments"(_: *@This(), args: struct {
    arg0: u32,
    @"...": []const php.Value,
}) !void {
    php.print("arg1 = {d}\n", .{args.arg0});
    for (args.@"...") |arg| php.print("{}\n", .{arg.kind()});
}
```
```php
<?php

list_arguments(1234, 1, 2.5, "Hello world", false, null, (object) []);

?>
```
```
arg1 = 1234
.integer
.float
.string
.boolean
.null
.object
```

Add the `@"???"` field to the argument struct if you wish to get named arguments as well:

```zig
const php = @import("php/root.zig");

pub fn @"call list_arguments"(_: *@This(), args: struct {
    arg0: u32,
    @"...": []const php.Value,
    @"???": ?*php.Array,
}) !void {
    php.print("arg1 = {d}\n", .{args.arg0});
    for (args.@"...") |arg| php.print("{}\n", .{arg.kind()});
    if (args.@"???") |named| {
        var iter = named.iterate(.{});
        while (iter.next()) |n_arg| {
            php.print("{s} = {}\n", .{ iter.key().string().slice(), n_arg.kind() });
        }
    }
}
```
```php
<?php

list_arguments(4567, false, cow: 'tasty', chicken: 1234);

?>
```
```
arg1 = 4567
.boolean
cow = .string
chicken = .integer
```