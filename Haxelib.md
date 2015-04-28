So you've mastered installing libraries and have a need to create one of your own. How do you start?

```bash
helm init
```

This will ask you a series of questions about your project and make assumptions based on what you already have installed. The end result is a `haxelib.json` file that will be created in your project root. It looks a bit like this.

```json
{
	"name": "HELM",
	"license": "MIT",
	"version": "0.1.0",
	"description": "Haxe Extended Library Manager",
	"url": "http://github.com/MattTuttle/helm/",
	"releasenote": "Initial version",
	"contributors": ["heardtheword"],
	"dependencies": {}
}
```

### Sharing with others

So you've got your project and want to share it with other people. You could go through the process of zipping up all of the folders yourself or you could let helm do it!

```bash
helm bundle
```

This will package all of your code/assets/etc into one compressed zip file that's even ready to send off to the repository server. It checks for a `.gitignore` file and will skip anything you don't want. You can even override that file with a `helmignore` file if that doesn't quite fit your needs.

### Ship It!

When you feel like you're ready to submit the project off to the repository server you'll need to use the `submit` command.

```bash
helm haxelib submit
```

This works similar to bundle in that it first creates a compressed version of your project and then sends it off to the repository server. Now everyone can enjoy your project!

If you need to test what is getting sent to the server the `bundle` command is very useful in checking the contents of what will be sent.

### But I don't have a username!!!

If that's the case, you'll be prompted after you try to submit if you'd like to register. Fill out a short list of questions and your package will be submitted in no time. If you want to register before you submit then run this command instead.

```bash
helm haxelib register
```

Need to check what projects you've submitted?

```bash
helm haxelib user username
```