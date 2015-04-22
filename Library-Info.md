## Finding Libraries

When you need to find a library on the server what do you do? Use `search` of course!

```bash
helm search lime
```

The results for this command show you any library that either has the name containing lime or one that may be tagged for lime.

```bash
lime          lime-samples  lime-tools    shaderblox    stub-libs
```

You can even search for multiple libraries at the same time.

```bash
helm search lime openfl
```

## Library Information

Finding information about a library is quick with helm.

```bash
helm info lime
```

The info is pulled from the server repository and presented in a concise format.

```bash
lime [https://github.com/openfl/lime]
A flexible lightweight layer for Haxe cross-platform developers

   Owner: singmajesty
 License: MIT
    Tags:

Versions: (current = 2.3.3)
2.3.3          2.3.2          2.3.1          2.3.1          2.3.0
2.2.2          2.2.1          2.2.0          2.1.3          2.1.2
2.1.1          2.1.0          2.0.6          2.0.5          2.0.4
2.0.3          2.0.2          2.0.1          2.0.0-beta     2.0.0-alpha.8
2.0.0-alpha.7  2.0.0-alpha.6  2.0.0-alpha.5  2.0.0-alpha.4  2.0.0-alpha.3
2.0.0-alpha.2  2.0.0-alpha    2.0.0          1.0.1          1.0.0
0.9.9          0.9.8          0.9.7          0.9.6          0.9.5
0.9.4          0.9.3          0.9.2          0.9.1          0.9.0
-----------
```