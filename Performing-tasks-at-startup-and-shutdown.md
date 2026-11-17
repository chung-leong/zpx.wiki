If you extension needs to perform a task at program startup or shutdown, doing so in the 
respective life-cycle handler is one option:

```zig
const php = @import("php/root.zig");

pub fn init() !@This() {
    php.print("init\n", .{});
    return .{ .stuff = 1234 };
}

pub fn deinit(_: *@This()) void {
    php.print("deinit\n", .{});
}

pub fn moduleStartup(_: *@This(), module_type: php.Module.Type, module_no: c_int) !void {
    php.print("moduleStartup: {}, {}\n", .{ module_type, module_no });
}

pub fn moduleShutdown(_: *@This(), module_type: php.Module.Type, module_no: c_int) !void {
    php.print("moduleShutdown: {}, {}\n", .{ module_type, module_no });
}

stuff: usize,
```
```php
<?php

// do nothing
```
```
init
moduleStartup: .persistent, 30
moduleShutdown: .persistent, 30
deinit
```

You can also just perform the task in the extension's `init` and `deinit` functions. 

In multithreaded PHP, `moduleStartup()` and `moduleShutdown()` are called once. That is also the case
for `init()` and `deinit()`.

## Performing tasks at request start and end

If you need to perform a task at the beginning of a request or after it has been handled, you 
should do so in the `requestStart` or `requestShutdown` handler:

```zig
const php = @import("php/root.zig");

pub fn init() !@This() {
    php.print("init: counter = 0\n", .{});
    return .{ .count = 0 };
}

pub fn deinit(self: *@This()) void {
    php.print("deinit: counter = {d}\n", .{self.count});
}

pub fn requestStartup(self: *@This(), _: php.Module.Type, _: c_int) !void {
    self.count += 1;
    php.print("requestStartup: counter = {d}\n", .{self.count});
}

pub fn requestShutdown(self: *@This(), _: php.Module.Type, _: c_int) !void {
    php.print("requestShutdown: counter = {d}\n", .{self.count});
}

count: usize,
```
```php
<?php

// do nothing
```
```
init: counter = 0
requestStartup: counter = 1
requestShutdown: counter = 1
deinit: counter = 0
```

Note how in the example `counter` is 0 in `deinit()` despite have been incremented by 
`requestStartup()`. This is because the `Extension` struct gets reset back to its initial state
after each request.

In multithreaded PHP, each thread receives a separate copy of the `Extension` struct.
