The easiest way to install the Zig compiler is using zvm, the 
[Zig Version Manager](https://www.zvm.app/). Simply run its install script in a terminal window:

**Linux & macOS:**
```sh
curl https://www.zvm.app/install.sh | bash
```

**Windows:**
```ps1
irm https://www.zvm.app/install.ps1 | iex
```

And follow any additional on-screen instructions.

To install Zig itself, use the following command:

```sh
zvm install 0.17.1
```

Run `zvm -h` to learn more.

---
[Bootstrapping a new extension](Bootstrapping-a-new-extension)