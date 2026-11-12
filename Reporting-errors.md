Use Zig's standard error mechanism to trigger exceptions on the PHP side:

```zig
const php = @import("php/root.zig");

pub fn @"call factorial"(_: *@This(), args: struct {
    number: u64,
}) !u64 {
    var result: u64 = 1;
    for (1..args.number + 1) |i| {
        result, const overflow = @mulWithOverflow(result, i);
        if (overflow != 0) return error.TooLarge;
    }
    return result;
}
```
```php
<?php

echo factorial(5), "\n";
echo factorial(100), "\n";
```
```
120
Exception: too large in /home/rwiggum/test.php:4
Stack trace:
#0 /home/rwiggum/test.php(4): factorial(100)
#1 {main}
```
