What good would a library manager be without being able to see what libraries you've already installed? The `list` command does just that.

```bash
helm list

# shortcut
helm ls
helm l
```

Doing this will present you with a listing of the local installed libraries.

```bash
/Users/itmbp/Projects/haxe/Hxp/
├─┬ dox@1.0.0
│ ├── hxargs@3.0.0
│ ├── hxparse@3.0.0
│ ├── hxtemplo@3.0.0
│ └── markdown@1.0.0
└── lime@2.3.2
```

### Checking global installed library

Just like [[install]], the `list` command has a global flag for checking libraries installed globally.

```bash
helm ls -g
```

### Flatten the results

Let's say you want to write a tool that checks what libraries are installed and need to parse through a list. The above results aren't very useful so how about a `--flat` flag?

```bash
helm ls --flat
```

```bash
/Users/itmbp/Projects/haxe/Hxp/
dox@1.0.0
hxargs@3.0.0
hxparse@3.0.0
hxtemplo@3.0.0
markdown@1.0.0
lime@2.3.2
```
