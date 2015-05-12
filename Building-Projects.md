What do you do with all of these amazing libraries you've installed? Why, build cool projects of course! Whack this into your favorite command line program and give it a whirl. Just make sure you've got a hxml file created first.

```bash
helm build
```

Basically what this is doing is looking for any `-lib` lines in your hxml file and it tells Haxe where to find them. If you've been using haxelib this should feel almost identical. In fact Helm uses Haxelib to do the heavy lifting and then puts everything back nicely when it's done. How cool is that?

So what if you've got a hxml file buried in your project folders. Something like a test hxml file you want to run for unit testing? No worries, we can do that too!

```bash
helm build unit/test.hxml
```

Now here's where it differs a bit from Haxe. Helm knows that you want to build from the unit folder so it uses that as the working directory. Now if you want to change the folder name to something else you don't have to update the source paths in hxml.