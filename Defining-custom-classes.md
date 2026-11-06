The parametric type `php.Class.Custom` is used to define a custom class. It accepts a struct type 
as an argument. Used a `@"export [name]"` declaration to export the class. The name may include
a namespace: 

```zig
const std = @import("std");

const php = @import("php/root.zig");
const getter = php.Object.getter;
const setter = php.Object.setter;

pub const @"export marvel\\Avenger" = php.Class.Custom(Avenger);

const Avenger = struct {
    pub const @"export Power" = Power;

    pub const @"get real_name" = getter(@This(), .real_name);
    pub const @"set real_name" = setter(@This(), .real_name);
    pub const @"get superhero_name" = getter(@This(), .superhero_name);
    pub const @"set superhero_name" = setter(@This(), .superhero_name);

    pub fn @"get power"(self: *@This()) *php.String {
        return switch (self.power) {
            inline else => |tag| php.String.static(@tagName(tag)),
        };
    }

    pub fn @"set power"(self: *@This(), name: *php.String) !void {
        self.power = inline for (comptime std.meta.fieldNames(Power)) |field_name| {
            if (name.matchStatic(field_name)) break @field(Power, field_name);
        } else return error.InvalidPower;
    }

    pub fn @"call show"(self: *@This(), _: struct {}) void {
        php.print("{s} = {s} ({})\n", .{
            self.superhero_name,
            self.real_name,
            self.power,
        });
    }

    const Power = enum { tech, mutant, occult, alien, training };

    real_name: []const u8 = "",
    superhero_name: []const u8 = "",
    power: Power = .training,
};
```
```
<?php

use marvel\Avenger;

$avenger = new Avenger("Ironman", "Tony Stark", "tech");
$avenger->show();
$avenger->power = 'mutant';
$avenger->show();

?>
```
```
Tony Stark = Ironman (.tech)
Tony Stark = Ironman (.mutant)
```

Typically you would have the definition of the custom struct in a separate file.

When the struct doesn't implement `init()` or `initSelf()`, the class's constructor would 
initialize its fields using its setters, with the arguments in the same order as the setters. In 
such a case, all fields must have default values. 

If implemented, the initialization function should be either 
`pub fn init(args: struct { ... }) !@This()` or 
`pub fn initSelf(self: *@This(), args: struct { ... }) !void`. The argument struct may be omitted.
Returning an error union is also optional. You'd need to implement `deinit()` as well. 

Named arguments can be used to initialize the object:

```php
<?php

$avenger = new Avenger(real_name: "Peter Parker", superhero_name: "Antman", power: "tech");
print_r($avenger);

?>
```
```
marvel\Avenger Object
(
    [real_name] => Peter Parker
    [superhero_name] => Antman
    [power] => tech
)
```

When the struct lacks an `iterate()` method, the default iteration method is used, which returns
results from every getter function:

```php
<?php

$avenger = new Avenger(real_name: "Peter Parker", superhero_name: "Antman", power: "tech");
foreach ($avenger as $key => $value) {
    echo "$key = $value\n";
}

?>
```
```
real_name = Peter Parker
superhero_name = Antman
power = tech
```
