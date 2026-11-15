You use `Class.Custom()` to define a custom class. It's a parametric type that accepts a struct 
type as an argument. This struct defines the custom class's behaviors and contents. Having defined
it, you export the custom class with an `@"export ..."` declaration in `Extension.zig`:

```zig
const php = @import("php/root.zig");

pub const @"export Point" = php.Class.Custom(struct {
    x: f64 = 0,
    y: f64 = 0,
});
```
```
<?php

$point = new Point;
print_r($point);

?>
```
```
Point Object
```

The example above does not do anything. It appears to be an empty object because the struct has no 
getter functions attached.

## Getters and setters

To declare a property getter, you use a `@"get ..."` declaration. You use a `@"set ..."` 
decalaration to declare a setter:

```zig
const php = @import("php/root.zig");

pub const @"export Point" = php.Class.Custom(struct {
    x: f64 = 0,
    y: f64 = 0,

    pub fn @"get x"(self: *@This()) f64 {
        return self.x;
    }

    pub fn @"set x"(self: *@This(), value: f64) void {
        self.x = value;
    }

    pub fn @"get y"(self: *@This()) f64 {
        return self.y;
    }

    pub fn @"set y"(self: *@This(), value: f64) void {
        self.y = value;
    }

    pub fn @"get normal"(self: *@This()) f64 {
        return @sqrt(self.x * self.x + self.y * self.y);
    }
});
```
```php
<?php

$point = new Point(x: 123, y: 456);
print_r($point);
```
```
Point Object
(
    [x] => 123
    [y] => 456
    [normal] => 472.29757568719
)
```

ZPX provides a pair of helper functions for creating simple getters and setters. The code above
can be written as follows:

```zig
const php = @import("php/root.zig");
const getter = php.Object.getter;
const setter = php.Object.setter;

pub const @"export Point" = php.Class.Custom(struct {
    x: f64 = 0,
    y: f64 = 0,

    pub const @"get x" = getter(@This(), .x);
    pub const @"set x" = setter(@This(), .x);
    pub const @"get y" = getter(@This(), .y);
    pub const @"set y" = setter(@This(), .y);

    pub fn @"get normal"(self: *@This()) f64 {
        return @sqrt(self.x * self.x + self.y * self.y);
    }
});
```

When all fields have getters/setters (as in this example), you can use the `@"user auto getters"`
and `@"user auto setters"` declarations to assign them automatically:

```zig
const php = @import("php/root.zig");

pub const @"export Point" = php.Class.Custom(struct {
    x: f64 = 0,
    y: f64 = 0,

    pub const @"use auto getters" = true;
    pub const @"use auto setters" = true;

    pub fn @"get normal"(self: *@This()) f64 {
        return @sqrt(self.x * self.x + self.y * self.y);
    }
});
```

## Object initialization

When the struct type given to `Class.Custom()` doesn't have an init function, ZPX will synthesize
one based on the struct's default values and its setters. 

## Object deinitialization

When the struct type has a `deinit()` function, it'll be called when an object gets 
garbage-collected:

```zig
const php = @import("php/root.zig");

pub const @"export Example" = php.Class.Custom(struct {
    pub fn deinit(_: *@This()) void {
        php.print("deinit\n", .{});
    }
});
```
```php
<?php

$object = new Example();
$object = null;
```
```
deinit
```

When `deinit()` isn't implemented, ZPX would try to automatically free all pointer fields:

```zig
const php = @import("php/root.zig");

pub const @"export Example" = php.Class.Custom(struct {
    pub fn init(args: struct {
        text: ?[]const u8,
    }) !@This() {
        return if (args.text) |text| .{
            .text = try php.allocator.dupe(u8, text),
        } else .{};
    }

    pub const @"use auto getters" = true;

    text: []const u8 = "Default text",
});
```
```php
<?php

$object = new Example();
print_r($object);
$object = new Example("Hello world");
print_r($object);
$object = null;
```
```
Example Object
(
    [text] => Default text
)
Example Object
(
    [text] => Hello world
)
```

The default deinit routine is designed to free fields that're set by auto-setters. If a field
is set to its default value, no attempt would be made to deallocate it. That's the case for 
the first object in the example above.

## Methods

TODO

## Static methods

TODO

---
[Class constants](Defining-constants#class-constants) |
[Receiving custom objects](Receiving-arguments#instances-of-custom-classes) | 
[Returning custom objects](Returning-values#instances-of-custom-classes)