What good would a library manager be without being able to see what libraries you've already installed? The `list` command does just that.

```bash
helm list

# shortcut
helm ls
helm l
```

Doing this will present you with a listing of the local installed libraries.

```bash
~/Projects/haxe/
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
~/Projects/haxe/
dox@1.0.0
hxargs@3.0.0
hxparse@3.0.0
hxtemplo@3.0.0
markdown@1.0.0
lime@2.3.2
```

### Check what version is installed

Need to quickly figure out what version is installed? Try the `which` command.

```bash
helm which haxepunk
```

This returns the path and version information in a simple format that could be parsed by a tool.

```bash
/usr/lib/haxe/lib/libs/haxepunk/ [2.4.3]
```

### Check for stale libraries

Libraries get updated from time to time and when they do you may want to know they're available.

```bash
helm outdated
```

This checks for any outdated libraries and returns information about the newest version. It doesn't install anything so don't worry about your code breaking if you use this command.

### Library XYZ is outdated! What do I do?

Stay calm my friend. You can get those libraries ship shape in no time.

```bash
helm upgrade
```

Running an upgrade will check for newer versions of all the libraries and install them. For git repositories this means a fresh pull from the server.