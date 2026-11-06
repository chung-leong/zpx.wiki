Go to this project's [release page](https://github.com/chung-leong/zig-php-ext/releases) and 
download the zip file `zig-php-ext-0.17.1`. Extract the directory stored inside to a place of 
your choosing and give it a new name. The directory will contain the following:

```
⚙️ build
📄 build.extra.zig
📄 build.php
📄 build.zig
📄 CHANGELOG.md
📄 composer.json
📄 composer.zig
📄 LICENSE
⚙️ package
📄 package.php
📁 src
📁 vendor
```


By now, we've exhausted the demonstrative possibities of our simple "hello" extension. Let us 
change it so it does something more useful. We want to make a function that calculates the hash
of the given data using the 
[CityHash](https://opensource.googleblog.com/2011/04/introducing-cityhash.html) algorithm. We'll 
start by changing the name of our extension. This information is retrieved from `composer.json`:

```json
{
    "name": "mycompany\/hello",
    "description": "A description of my application",
    "version": "0.1.0"
}
```

We'll change the name to "city-hash" and bump the version number up to 0.17.0:

```json
{
    "name": "mycompany\/city-hash",
    "description": "A description of my application",
    "version": "0.17.0"
}
```

Now we'll to get a library file named `php_city_hash.so` (`.dll` on Windows, `.dylib` on MacOS).