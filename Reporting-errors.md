Use Zig's standard error mechanism to trigger exceptions on the PHP side:

```zig
pub fn @"call greet"(self: *@This(), args: struct {
    recipient: union(enum) {
        one: []const u8,
        multiple: [][]const u8,
    },
}) !void {
    switch (args.recipient) {
        .one => |name| php.print("{s}, {s}!\n", .{ self.greeting, name }),
        .multiple => |names| for (names) |name| {
            if (std.mem.eql(u8, name, "Dan")) {
                return error.TheManIsDeaf;
            }
            php.print("{s}, {s}!\n", .{ self.greeting, name });
        },
    }
}
```
```php
<?php

greet('Alice');
greet([ 'Bob', 'Charlie', 'Dan' ]);

?>
```
```
Hello, Alice!
Hello, Bob!
Hello, Charlie!
PHP Fatal error:  Uncaught Exception: the man is deaf in /home/cleong/zig-php-ext/examples/hello/test.php:4
```
