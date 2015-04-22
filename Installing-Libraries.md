Libraries can be installed in a local folder or globally. Helm only installs a single version of a library in each location and will attempt to resolve any dependencies upon installation.

```bash
helm install openfl

# install multiple libraries in one call
helm install hxcpp format

# shorthand version same as first command
helm i openfl
```

**Tip:** Assuming you have a haxelib.json file in your directory you can simply call `haxelib install` and it will install any dependencies for your project.

### Install globally

Certain libraries you may want to use globally. Helm by default will install everything locally but you can change that with the `-g` flag.

```bash
helm install -g markdown

# you can use all of the other features of install globally as well
helm install -g haxepunk flixel@1.0.0 flambe
```

### Installing a specific version

Sometimes you need a specific version of a library. Maybe the code you wrote is for a legacy version or you need a bleeding edge version. Whatever the case you can install that version using the following command

```
helm i format@3.1.2

# if a library doesn't have a specific version it will install the latest
helm i lime@2.0.4 hxcpp format@3.1.2
```

### Installing from git

Another option is to install from a git server. This could be BitBucket, GitHub, or even your own personal git server.

```bash
helm i https://bitbucket.org/username/project.git

# to install a branch use a pound sign
helm i git@myserver.com:path/to/repo.git#branch_name

# shortcut for github
helm i HaxeFoundation/hxcpp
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