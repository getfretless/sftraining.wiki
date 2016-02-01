# Building a Gem

Let's try to build the gem, just to make sure we haven't broken anything. Simply run `gem build` with the gemspec file as an argument.

```shell
$ gem build mutantcorp-mutant.gemspec
  Successfully built RubyGem
  Name: mutantcorp-mutant
  Version: 0.1.0
  File: mutantcorp-mutant-0.1.0.gem
```

There should be a new file called _mutantcorp-mutant-0.1.0.gem_. That file contains your built gem and is the only file someone else would need in order to use the code in the gem.

Now we can install it with `gem install`!

```shell
$ gem install mutantcorp-mutant
Successfully installed mutantcorp-mutant-0.1.0
1 gem installed
```

Let's use the `gem list` and confirm that `mutantcorp-mutant` is in the list.

```shell
$ gem list | grep mutant
mutantcorp-mutant (0.1.0)
```

Now that it's installed, let's try requiring it in a Pry session. Remember that `require` wants a _file_. The main file for our gem is `lib/mutantcorp/mutant`. Since our `spec.require_paths` include `"lib"`, the file we need to require to use our gem is `mutantcorps/mutant`.

```ruby
[1] pry(main)> require 'mutantcorp/mutant'
=> true
```

Try accessing the `Mutant` module.

```ruby
[2] pry(main)> Mutantcorp::Mutant
=> Mutantcorp::Mutant
```

It's there! Very nice.

Let's exit Pry and uninstall the gem for now.

```shell
$ gem uninstall mutantcorp-mutant
```

You'll be asked if you want to uninstall the _console_ and _setup_ executables as well. Answer with a 'Y'.

```shell
Remove executables:
	console, setup

in addition to the gem? [Yn]  Y
Removing console
Removing setup
Successfully uninstalled mutantcorp-mutant-0.1.0
```

Building the gem placed the built file `mutantcorp-mutant-0.1.0.gem` in the gem's project folder. If the compiled gem gets committed to the gem's repo, it will create problems down the road.

Run `git status`, and you'll see that the _gem_ file is currently untracked, but not ignored.

```shell
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	mutantcorp-mutant-0.1.0.gem
```

Let's add a line to `.gitignore` to tell Git to ignore any files whose names end in _gem_ within this project.

Add the following new line to `.gitignore`:

```shell
*gem
```

Check `git status` again, and you'll find that Git ignores that file completely.

With that under control, let's commit this initial version of our gem, even though it doesn't really do anything except build.

Next, we'll look at the actual code in our gem.

### [[Next: Mutant Gem|MR18 Mutant Gem]]
