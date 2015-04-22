Including libraries in your project is great but what if it has a shiny tool to use? Use the `run` command!

```bash
helm run lime
```

Look at that glorious logo!

```
 ___
/\_ \    __
\//\ \  /\_\    ___ ___      __
  \ \ \ \/\ \ /' __` __`\  /'__`\
   \_\ \_\ \ \/\ \/\ \/\ \/\  __/
   /\____\\ \_\ \_\ \_\ \_\ \____\
   \/____/ \/_/\/_/\/_/\/_/\/____/

Lime Command-Line Tools (2.3.2)
Use lime setup to configure platforms or lime help for more commands
```

### Yeah, but I want my library to do cool stuff to!

Hold them horses buckaroo! You've got to do a few things first. First thing is you need a `run.n` file. That's a neko file named `run.n` at the root folder of your project. Haven't got one? Well, here's an hxml file to get you started.

#### run.hxml
```hxml
-neko run.n
-main Tool
-cp tools
```

Create a `Tool.hx` file in a `tools` folder and run the command `haxe run.hxml` from the root folder. If everything goes right you'll be staring at your very own `run.n` file.

Now all you need to do is publish your project so everyone else can use your super useful tool.