When an argument is a struct, on the PHP side it accepts an associative array:

```zig
const php = @import("php/root.zig");

const Power = enum { tech, mutant, occult, alien, training };

const Avenger = struct {
    real_name: []const u8,
    superhero_name: []const u8,
    power: Power = .training,
};

pub const @"export Power" = Power;

pub fn @"call show"(_: *@This(), args: struct {
    avenger: Avenger,
}) !void {
    php.print("{s} = {s} ({})\n", .{
        args.avenger.superhero_name,
        args.avenger.real_name,
        args.avenger.power,
    });
}
```
```php
<?php

show([ 'real_name' => "Tony Stark", 'superhero_name' => "Ironman", 'power' => Power::tech ]);

?>
```
```
Ironman = Tony Stark (.tech)
```

An object is also acceptable:

```php
<?php

class Superhero {
    function __construct($real_name, $superhero_name, $power) {
        $this->real_name = $real_name;
        $this->superhero_name = $superhero_name;
        $this->power = $power;
    }
}

show(new Superhero("Tony Stark", "Ironman", 'tech'));

?>
```
```
Ironman = Tony Stark (.tech)
```

A function can also easily accept a list of structs:

```zig
pub fn @"call assemble"(_: *@This(), args: struct {
    avengers: []Avenger,
}) !void {
    for (args.avengers) |a| {
        php.print("{s} = {s} ({})\n", .{
            a.superhero_name,
            a.real_name,
            a.power,
        });
    }
}
```
```php
<?php

assemble([
    [ 'real_name' => "Tony Stark", 'superhero_name' => "Ironman", 'power' => 'tech' ],
    [ 'real_name' => "Natalia Romanov", 'superhero_name' => "Black Widow" ],
    [ 'real_name' => "Peter Parker", 'superhero_name' => "Blue Beetle", 'power' => 'mutant' ],
]);

?>
```
```
Ironman = Tony Stark (.tech)
Black Widow = Natalia Romanov (.training)
Blue Beetle = Peter Parker (.mutant)
```

Notice that enum can accept either an integer or a string.