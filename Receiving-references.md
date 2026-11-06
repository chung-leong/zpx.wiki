Use a pointer to `php.Value` if your function needs a by-ref argument:

```zig
const php = @import("php/root.zig");

pub fn @"call set_text"(_: *@This(), args: struct {
    value: *php.Value,
}) !void {
    args.value.release();
    args.value.* = .fromString(.static("Hello world"));
}
```
```php
<?php

set_text($text);
echo $text, "\n";

?>
```
```
Hello world
```

`Value` represents a PHP variant--a.k.a. `zval`.
