In this exercise we're going to create a PHP extension with the help of Google Gemini. I don't 
know if it's the best AI for this purpose. I'm using it simply because it's right there in my
browser homepage. We're going to ask Gemini to generate a couple text-matching functions for us.
We'll then slot them into our extension.

## Getting started

We'll generate a function first. We'll start with something easy: matching text against a Regular
Expression.

> Please generate a function in Zig that returns true when the given string matches the regular 
> expression /^\$\w+$/. Call it isVariableName.

The following is Gemini's effort:

```zig
/// Returns true if the string matches the regex /^\$\w+$/
/// Matches a leading '$' followed by one or more alphanumeric/underscore characters.
pub fn isVariableName(text: []const u8) bool {
    // Must start with '$' and have at least one character after it
    if (text.len < 2 or text[0] != '$') {
        return false;
    }

    // Verify all remaining characters fit the \w class: [A-Za-z0-9_]
    for (text[1..]) |c| {
        switch (c) {
            'A'...'Z', 'a'...'z', '0'...'9', '_' => continue,
            else => return false,
        }
    }

    return true;
}
```

That looks right. We'll now create the extension. [Install the Zig compiler](Installing-Zig) if 
you don't have it yet. Then download the latest release of ZPX from the project's 
[release page](https://github.com/chung-leong/zpx/releases). Unzip the file and rename the
directory to `gemini`.

Open `composer.json` and change the name of the extension to `gemini`:

```json
{
    "name": "mycompany\/gemini",
    "description": "A description of my application",
    "version": "0.1.0"
}
```

Copy Gemini's code and save it as `gemini.zig` in the sub-directory `src`. Then open 
`src/Extension.zig` and replace the boilerplate code with the following:

```zig
const std = @import("std");

const gemini = @import("gemini.zig");
const php = @import("php/root.zig");

pub fn @"call is_variable_name"(_: *@This(), args: struct {
    text: []const u8,
}) bool {
    return gemini.isVariableName(args.text);
}
```

The special `@"call ..."` syntax indicates the function is meant for PHP. It accepts one argument
on the PHP side: `text`, a string. We simply pass this to the function we got from Gemini.

In a bash window, run `./build menu`. Go to the "Optmization level" sub-menu and select 
"ReleaseFast". This setting creates an extension that runs faster at the expense of higher memory
usage. 

![build menu](img/build-menu-optimize-fast.png)

Go back to the main menu and select "Build". After a while you should see the path to the newly 
created dynamic-linked library:


```
Building extension at optimization level "ReleaseFast" for PHP 8.5 (linux/x86_64)
Downloading https://downloads.php.net/~windows/releases/php-devel-pack-8.5.12-1-nts-Win32-vs17-x64.zip
Created 1 dynamic-linked library:

extensions/8.5/php_gemini.so
```

Create a test script:

```php
<?php

echo 'is_variable_name("hello world") => ', is_variable_name("hello world"), "\n";
echo 'is_variable_name("\$hello") => ', is_variable_name("\$hello"), "\n";
```

Then run it using php-cli with the extension loaded:

```sh
php -d extension=extensions/8.5/php_gemini.so test.php
```

The result you should get:

```
is_variable_name("hello world") => 
is_variable_name("\$hello") => 1
```

Running in a loop, our function is about 20-30% fast than the equivalent call to `preg_match()`. 
We don't see a massive gain probably because PHP caches compiled regular expressions. In a real
life scenario, the difference should be bigger.

## A more challenging task

Suppose our applicable needs to search for a certain set of sub-strings and replace them with the
corresponding strings from another set. To be more specific, suppose we want to put `**` before 
and after the names of US states. In PHP, we would do this:

```php
<?php

$states = [
    "Alabama",
    "Alaska",
    "Arizona",
    "Arkansas",
    "California",
    "Colorado",
    "Connecticut",
    "Delaware",
    "Florida",
    "Georgia",
    "Hawaii",
    "Idaho",
    "Illinois",
    "Indiana",
    "Iowa",
    "Kansas",
    "Kentucky",
    "Louisiana",
    "Maine",
    "Maryland",
    "Massachusetts",
    "Michigan",
    "Minnesota",
    "Mississippi",
    "Missouri",
    "Montana",
    "Nebraska",
    "Nevada",
    "New Hampshire",
    "New Jersey",
    "New Mexico",
    "New York",
    "North Carolina",
    "North Dakota",
    "Ohio",
    "Oklahoma",
    "Oregon",
    "Pennsylvania",
    "Rhode Island",
    "South Carolina",
    "South Dakota",
    "Tennessee",
    "Texas",
    "Utah",
    "Vermont",
    "Virginia",
    "Washington",
    "West Virginia",
    "Wisconsin",
    "Wyoming"
];

$text = file_get_contents(__DIR__ . "/sample.txt");
$replacements = [];
foreach ($states as $state) {
    $replacements[$state] = "**$state**";
}
echo strtr($text, $replacements);
```

Can we do this faster with the help of native code? The best known algorithm for searching through
text is the Boyer-Moore algorithm. That's for finding one sub-string. Is there a multi-string 
version? I asked Gemini and got the Wu-Manber algorithm as the answer. 

So here's the prompt that I gave to Gemini:

> Please generate Zig code for text replacement using the Wu-Manber algorithm. The input is a
> struct whose field names are the search strings and the values are the replacements. I'm
> using Zig 0.17.1.

Gemini's initial effort looks right, but on closer inspection I noticed that it's performing 
construction of the advancement table at runtime even through the search strings are comptime 
known. So I issued a second prompt:

> Build the shift table at comptime.

Gemini duly complied. Unfortunately, there were problems with the code, mainly due to changes
to Zig going from 0.16 to 0.17. Each time I pointed this out the AI was able to correct the 
issue. After a few tries I got something that works. As a final request, I asked the AI to 
preallocate memory for the result, knowing that the replacements would cause the string to 
expand:

> Provide result with the initial capacity of 125% of the input string.

The following is the result (no corrections from me):

```zig
/// A zero-allocation, comptime-compiled multi-pattern text replacer.
pub fn ComptimeReplacer(comptime RulesStruct: type) type {
    const struct_info = @typeInfo(RulesStruct).@"struct";
    const pattern_count = struct_info.field_names.len;
    const B = 2; // Block size for hash/shift table

    // Calculate minimum pattern length at compile-time
    const min_len = comptime blk: {
        var len: usize = std.math.maxInt(usize);
        for (struct_info.field_names) |name| {
            if (name.len < B) {
                @compileError("Wu-Manber requires all search keys to be at least as long as the block size (B = 2). Short key found: '" ++ name ++ "'");
            }
            if (len > name.len) len = name.len;
        }
        break :blk len;
    };

    // Precompute lookup tables at compile-time
    const tables = comptime blk: {
        const TableSize = 65536; // 2^16 for B=2 byte pairings

        var shift_table: [TableSize]usize = @splat(min_len - B + 1);
        var hash_table: [TableSize]?usize = @splat(null);
        var next_pattern: [pattern_count]?usize = @splat(null);

        // Build SHIFT table
        for (struct_info.field_names, 0..) |pattern, p_idx| {
            var j: usize = B;
            while (j <= min_len) : (j += 1) {
                const block = pattern[j - B .. j];
                const h = (@as(u16, block[0]) << 8) | block[1];
                const shift_val = min_len - j;
                if (shift_val < shift_table[h]) {
                    shift_table[h] = shift_val;
                }
            }

            // Add pattern pointer into the structural HASH chains using its ending min_len block
            const suffix_block = pattern[min_len - B .. min_len];
            const h = (@as(u16, suffix_block[0]) << 8) | suffix_block[1];

            next_pattern[p_idx] = hash_table[h];
            hash_table[h] = p_idx;
        }

        break :blk .{
            .shift = shift_table,
            .hash = hash_table,
            .next = next_pattern,
        };
    };

    return struct {
        const Self = @This();

        replacements: [pattern_count][]const u8,

        pub fn init(rules: RulesStruct) Self {
            var self: Self = undefined;
            inline for (struct_info.field_names, 0..) |name, i| {
                if (struct_info.field_types[i] != []const u8) {
                    @compileError("All values in the replacement struct must be of type []const u8");
                }
                self.replacements[i] = @field(rules, name);
            }
            return self;
        }

        pub fn replace(self: Self, allocator: std.mem.Allocator, text: []const u8) ![]const u8 {
            // Calculate 125% capacity: text.len + (text.len / 4)
            // Using a safe math check to prevent integer overflow on massive inputs
            const extra_capacity = text.len / 4;
            const initial_capacity = blk: {
                const res, const overflow = @addWithOverflow(text.len, extra_capacity);
                if (overflow != 0) break :blk text.len; // Fallback to raw text length if it overflows
                break :blk res;
            };

            // Initialize ArrayList with pre-allocated 125% capacity headroom
            var result = try std.ArrayList(u8).initCapacity(allocator, initial_capacity);
            errdefer result.deinit(allocator);

            var i: usize = min_len;
            var last_flush_idx: usize = 0;

            while (i <= text.len) {
                const block = text[i - B .. i];
                const h = (@as(u16, block[0]) << 8) | block[1];
                const shift_val = tables.shift[h];

                if (shift_val == 0) {
                    var maybe_p_idx = tables.hash[h];
                    var matched_idx: ?usize = null;
                    var longest_match: usize = 0;
                    const start_pos = i - min_len;

                    while (maybe_p_idx) |p_idx| {
                        const pat = struct_info.field_names[p_idx];

                        if (start_pos + pat.len <= text.len) {
                            if (std.mem.eql(u8, text[start_pos .. start_pos + pat.len], pat)) {
                                if (pat.len > longest_match) {
                                    longest_match = pat.len;
                                    matched_idx = p_idx;
                                }
                            }
                        }
                        maybe_p_idx = tables.next[p_idx];
                    }

                    if (matched_idx) |p_idx| {
                        // Flush preceding unmatched text
                        try result.appendSlice(allocator, text[last_flush_idx..start_pos]);
                        // Append substitution token
                        try result.appendSlice(allocator, self.replacements[p_idx]);

                        // FIX: Advance the window 'i' to end exactly at the next minimum window size
                        // following the matched pattern sequence.
                        last_flush_idx = start_pos + longest_match;
                        i = last_flush_idx + min_len;
                        continue;
                    }

                    i += 1;
                } else {
                    i += shift_val;
                }
            }

            if (last_flush_idx < text.len) {
                try result.appendSlice(allocator, text[last_flush_idx..]);
            }

            return result.toOwnedSlice(allocator);
        }
    };
}
```

Copy the above code into `gemini.zig`. To use it, we need to provide `ComptimeReplacer()` with a 
struct type. We define that in `Extension.zig` with the following:

```zig
const StateReplacements = init: {
    const field_types: [states.len]type = @splat([]const u8);
    const field_attributes: [states.len]std.lang.Type.Struct.FieldAttributes = @splat(.{});
    break :init @Struct(.auto, null, &states, &field_types, &field_attributes);
};

const states = [_][]const u8{
    "Alabama",
    "Alaska",
    "Arizona",
    "Arkansas",
    "California",
    "Colorado",
    "Connecticut",
    "Delaware",
    "Florida",
    "Georgia",
    "Hawaii",
    "Idaho",
    "Illinois",
    "Indiana",
    "Iowa",
    "Kansas",
    "Kentucky",
    "Louisiana",
    "Maine",
    "Maryland",
    "Massachusetts",
    "Michigan",
    "Minnesota",
    "Mississippi",
    "Missouri",
    "Montana",
    "Nebraska",
    "Nevada",
    "New Hampshire",
    "New Jersey",
    "New Mexico",
    "New York",
    "North Carolina",
    "North Dakota",
    "Ohio",
    "Oklahoma",
    "Oregon",
    "Pennsylvania",
    "Rhode Island",
    "South Carolina",
    "South Dakota",
    "Tennessee",
    "Texas",
    "Utah",
    "Vermont",
    "Virginia",
    "Washington",
    "West Virginia",
    "Wisconsin",
    "Wyoming",
};
```

Here, we're using `@Struct` to define a struct programmatically from a list of strings. `@splat()` 
is used to copy the same value across an array.

Because our PHP function is going to return dynamically allocated memory, we need an allocator 
from the caller:

```zig
pub fn @"call replace_states"(_: *@This(), allocator: std.mem.Allocator, args: struct {
    text: []const u8,
    replacements: StateReplacements,
}) ![]const u8 {
    const replacer: gemini.ComptimeReplacer(StateReplacements) = .init(args.replacements);
    return try replacer.replace(allocator, args.text);
}
```

This function accepts two arguments on the PHP side: `text` and `replacements`, with the latter
being the struct we've just defined.

The only thing we need to change in our PHP test script is the call to `strtr()`:

```php
echo replace_states($text, $replacements);
```

Benchmarking our new function I found that it's slightly slower than `strtr()` when the input 
string is relatively short (~1K). When the text is longer (~60K), the function completes the job
about 30-40% quicker. 

## Conclusion

I hope you find this exercise interesting. Personally, I'm not a huge fan of vibe coding. Over
reliance on agentic coding could easily lead to unmaintainable codebases. When used in a limited 
fashion and in a manner where an AI's abilities compliment a human programmer's skills and 
experience, I think it can yield major benefits. PHP programmers generally work at a higher level. 
Having a partner who can program at a lower level makes perfect sense.
