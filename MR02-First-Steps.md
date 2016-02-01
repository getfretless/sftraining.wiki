# First Steps

In this unit, we'll do the following:
* Create a "hello world" style Ruby script
* Make a script executable

We'll learn about the following concepts or tools:
* Ruby interpreter
* Shebang interpreter directives
* UNIX: `chmod`

## Creating an executable Ruby script

Carl Sagan said, "If you wish to make an apple pie from scratch, you must first invent the universe."

Similarly<sup name="a1">[1](#f1)</sup>, if you wish to make a command-line script that compiles unstoppable teams of extraordinary mutants, you must first know how to create a command-line script, period.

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

### Making it executable

If you've ever looked at UNIX shell scripts, you may have noticed that they start with a line that begins with the characters `#!`, commonly called a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)). That line tells the shell where to find the interpreter for the script.

We could include the direct path to `ruby`, like so:

```ruby
#!/usr/bin/ruby
```

But hardcoding the path to the interpreter would break under several circumstances. It would cease to work if we ran the script on a machine where the Ruby interpreter were in a different location. If we use a tool to help us manage multiple versions of Ruby on the same machine, the hardcoded path would not be guaranteed to give us the correct Ruby version for our script.

Instead, we can use `env` to find the interpreter's location for us. Add the shebang interpreter directive to the beginning of `roster.rb`. It must be _the very first line_ in the file.

_roster.rb_
```ruby
#!/usr/bin/env ruby
puts 'Hello, mutant collector!'

```

That line means something if we use our shell (terminal) to execute it. Ruby treats the directive as a comment, thanks to the `#` character.

The script still isn't executable though. Back in the terminal, have a look at the access permissions for `roster.rb` with the `ls -l` command:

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
Hello, mutant collector!
```

> `.` can be used to refer to the current directory, much like `..` refers to the parent directory, and `~` refers to the current user's home directory.

It's executable now, but it doesn't do much. Still, this might be a good time to put it under source code management.

<small><a name="f1"><sup>1</sup></a>This is not very similar, but quoting profound thinkers makes us seem profound. [↩](#user-content-a1)</small>

### [[Next: Creating a Local Git Repository|MR03 Local Git Repo]]
