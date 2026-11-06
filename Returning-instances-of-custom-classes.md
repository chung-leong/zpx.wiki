The custom struct is stored within a PHP object. You can obtain a pointer to the container object 
using `Object.fromCustom()`:

```zig
pub fn @"call same"(_: *@This(), args: struct {
    avenger: *Avenger,
}) *php.Object {
    const object = php.Object.fromCustom(args.avenger);
    return object.retain();
}
```
```php
$ironman = new Avenger("Ironman", "Tony Stark", "tech");
debug_zval_dump(same($ironman));
debug_zval_dump(same($ironman));
```
```
object(marvel\Avenger)#5 (3) refcount(2){
  ["real_name"]=>
  string(7) "Ironman" refcount(1)
  ["superhero_name"]=>
  string(10) "Tony Stark" refcount(1)
  ["power"]=>
  string(4) "tech" interned
}
object(marvel\Avenger)#5 (3) refcount(2){
  ["real_name"]=>
  string(7) "Ironman" refcount(1)
  ["superhero_name"]=>
  string(10) "Tony Stark" refcount(1)
  ["power"]=>
  string(4) "tech" interned
}
```

The function uses [@fieldParentPtr()](https://ziglang.org/documentation/0.17.0/#fieldParentPtr) to
obtain a pointer to the container.

`Object.retain()` bumps the refcount up by one and returns the object. We have to call it here 
since we're creating a new reference to the object by returning it.

Use `Object.createCustom()` to create new instances of the custom class:

```zig
pub fn @"call make_worthy"(_: *@This(), args: struct {
    real_name: []const u8,
}) !*php.Object {
    const avenger: Avenger = .{
        .superhero_name = try php.allocator.dupe(u8, "Thor"),
        .real_name = try php.allocator.dupe(u8, args.real_name),
        .power = .alien,
    };
    return .createCustom(Avenger, avenger);
}
```
```php
<?php

$joe = make_worthy("Random Joe");
print_r($joe);

?>
```
```
marvel\Avenger Object
(
    [real_name] => Random Joe
    [superhero_name] => Thor
    [power] => alien
)
```