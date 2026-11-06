Use pointers to the custom struct in the argument struct to accept objects of the custom class:

```zig
pub fn @"call assemble"(_: *@This(), args: struct {
    avengers: []*Avenger,
}) void {
    for (args.avengers) |avenger| avenger.@"call show"(.{});
}
```
```php
<?php

assemble([ 
    new Avenger("Ironman", "Tony Stark", "tech"),
    new Avenger("Thor", "Thor Odinson", "alien"),
    new Avenger("Hulk", "Bruce Banner", "mutant"),
    new Avenger("Peter Parker", "Wolverine", "mutant"),
]);

?>
```
```
Tony Stark = Ironman (.tech)
Thor Odinson = Thor (.alien)
Bruce Banner = Hulk (.mutant)
Wolverine = Peter Parker (.mutant)
```