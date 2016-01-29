# Mutant Roster

The exalted leaders in the corner offices of ACME, Inc. are looking for the next big thing. They've heard that kids these days love superheroes and electronic dance music. That latter scares them, but superheroes sound non-threatening.

Extensive market research into the superhero craze has led them to fixate on one word: _Mutant_.

They don't know what to do with that, but they've told us we should build a system that allows "kids today" (they keep using that phrase) to compile a roster of mutants.

Graphical user interfaces scare ACME's leaders, so we've been asked to write an interactive command-line program for building mutant rosters. We strongly suspect this is busywork to get us to learn Ruby.

## Creating an executable Ruby script

Carl Sagan said, "If you wish to make an apple pie from scratch, you must first invent the universe."

Similarly<sup>*</sup>, if you wish to make a command-line script that compiles unstoppable teams of extraordinary mutants, you must first know how to create a command-line script, period.

<small><sup>*</sup>This is not very similar, but quoting profound thinkers makes us seem profound.</small>

### Create a "hello world" script

Let's make the simplest Ruby script we can.

Create a new directory for your project.

```shell
$ mkdir roster
$ cd roster
```

Create a `roster.rb` file with a simple "hello world" statement.

```shell
$ echo "puts 'Hello, mutants!'" >> roster.rb
```

To run the script, we have to pass it as an argument to the Ruby interpreter.

```shell
$ ruby roster.rb
```

That's too much typing! Let's make the script directly executable.

If you've ever looked at UNIX shell scripts, you may have noticed that they start with a line that begins `#!`. That line tells the shell where to find the interpreter for the script. We could include the direct path to `ruby`, but that would break if we ran the script on a machine where the Ruby interpreter were in a different location. Instead, we can use `env` to find the location for us. Update `roster.rb` with the so-called "shebang". It must be _the very first line_ in the file.

_roster.rb_
```ruby
#!/usr/bin/env ruby
puts 'Hello, mutants!'

```

That line means something if we use our shell (terminal) to execute it. Ruby treats the shebang as a comment, thanks to the `#` character.

It's not executable yet though. Back in the terminal, have a look at the access permissions for `roster.rb` with the `ls -l` command:

```shell
$ ls -l roster.rb
-rw-r--r--  1 dstrus  staff  43 Jan 28 20:52 roster.rb
```

The first ten characters that print, `-rw-r--r--`, indicate the access permissions for the file `roster.rb`. Right now, it is not executable.

> [Read more about Unix permissions.](https://en.wikipedia.org/wiki/File_system_permissions#Notation_of_traditional_Unix_permissions)

We have to use `chmod` to add execute permissions:

```shell
$ chmod +x roster.rb
```

> [Read more about `chmod`.](https://en.wikipedia.org/wiki/Chmod)

Now run `ls -l` again.

```shell
$ ls -l roster.rb   
-rwxr-xr-x  1 dstrus  staff  43 Jan 28 20:52 roster.rb
```

Those `x`s mean that it's executable now.

UNIX will not look in the current directory for executables (unless that directory happens to be in your PATH), so we'll have to explicitly tell it the path when we run it.

```shell
$ ./roster.rb
Hello, mutants!
```

> `.` can be used to refer to the current directory, much like `..` refers to the parent directory, and `~` refers to the current user's home directory.

It's executable now, but it doesn't do much.

## Gathering the vital statistics of a single mutant.

We're starting small. Prompt the user for the following pieces of data regarding a single mutant:
* Real name (_e.g._ Dave)
* Mutant name (_e.g._ Terrificman)
* Power (_e.g._ stopping time)
