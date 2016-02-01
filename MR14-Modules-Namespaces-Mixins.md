# Modules: Namespaces and Mixins

In this unit, we'll do the following:
* Extract our monkey patch into a module

We'll learn about the following concepts or tools:
* Modules
* Namespaces
* Mixins
* `Module#include`
* Module directory structure conventions

Opening built-in classes and modifying them directly isn't to safest way to add monkey patches, even once you've decided to do so. It would be better to define our patched methods in a module, and mix those modules into the classes we want to change.

Slow down there, buddy! What's this _module_ business?

Modules serve two purposes in Ruby:
* Namespaces
* Mixins

## Namespaces

I previously mentioned placing `humanize` in a module, as an alternative to monkey patching.

> We could make a module to hold utility methods like this one.

In that case, we would be using the module as a namespace: A wrapper of sorts to avoid naming collisions that arise when defining our data and methods in the same scope as everything else—in `main` for example.

Modules look a lot like classes. Like classes, they're constants; thus, module names start with a capital letter.

```ruby
module StringUtilities
end
```

You can define methods on modules in the same manner as class methods.

```ruby
module StringUtilities
  def self.humanize(str)
    str.to_s.gsub('_', ' ')
  end
end
```

We can invoke that method like this:

```ruby
[1] pry(main)> StringUtilities.humanize 'my_underscored_thing'
=> "my underscored thing"
```

This avoids monkey patching, and it still reads well.

Unlike classes, modules cannot be instantiated. There's no `StringUtilities.new`.

```ruby
[2] pry(main)> StringUtilities.new
```
```shell
NoMethodError: undefined method `new' for StringUtilities:Module
```

But modules _can_ have instance methods.

## Mixins

Aside from providing a namespace, a module can act as a _mixin_. Let's change `humanize` to an instance method.

```ruby
module StringUtilities
  def humanize
    self.to_s.gsub('_', ' ')
  end
end
```

Now `humanize` requires an instance to act upon. It even acts upon the instance via `self`. We've discussed the fact that you can't create an instance of a method. But you _can_ mix the module into a class with `include`.

> The presence of both `require` and `include` creates a fair amount of confusion for programmers moving to Ruby from other languages. They are completely unrelated methods in Ruby: `require` loads a file; `include` mixes in a module, and has nothing to do with the name of the file it's defined in. So: **`require` files**; **`include` modules**.

A mixed-in module behaves very much like the superclass (parent class) from which a class inherits. In Ruby, classes can only inherit from one direct parent class, but they can include all the modules we can throw at them. This is Ruby's alternative to the _multiple-inheritance_ found in some other languages.

Let's try mixing the `StringUtilities` into the `String` class.

```ruby
module StringUtilities
  def humanize
    self.to_s.gsub('_', ' ')
  end
end

class String
  include StringUtilities
end
```

```ruby
[1] pry(main)> 'slithering_snake_will_slither'.humanize
=> "slithering snake will slither"
```

Nice! But what advantage does this have over defining `humanize` directly on `String` in the first place?

Even after our module is included in a class, the module's methods continue to live in the module. The class contains a _reference_ to it. So if we were to make changes to our module at runtime, _after_ it had been mixed into a class, those changes would still effect the class.

The fact that the method lives in the module can help with debugging when things get complicated: We know right where to look for the definition if we get an error. With monkey patching done without mixins, classes can be reopened and modified wherever we want, so finding their definitions can be a messy endeavor—and that's only after we figure out that the behavior is from a monkey patch, which is not always easy to determine.

To be clear, we're still monkey patching here. But we're doing it in a cleaner way. We can make it even cleaner though.

Rather than re-open `String` like so...

```ruby
class String
  include StringUtilities
end
```

...we can just call the `include` method on the `String` class.

```ruby
String.include StringUtilities
```

Besides being more succinct, it's removes any risk of accidentally redefining `String` when we mean to re-open it.

`Module#include` (which is mixed into `Class`) used to be private, so `String.include` would not have worked. We could work around that, however, by using `send`.

```ruby
String.send :include, StringUtilities
```

We have no compelling reason to break compatibility with older Rubies over such a thing, so we'll use this syntax.

Did you notice that I included `to_s` in this version of `humanize`?

```ruby
module StringUtilities
  def humanize
    self.to_s.gsub('_', ' ')
  end
end
```

That means I can mix this into `Symbol` without changing anything.

```ruby
Symbol.send :include, StringUtilities
```

And it works!

```ruby
[1] pry(main)> :slithering_snake_will_slither.humanize
=> "slithering snake will slither"
```

Suddenly, having separate _string.rb_ and _symbol.rb_ files seems silly. What we really need is a file for our new module.

`StringUtilities` isn't precisely accurate anymore. `Humanizing` might be a better module name.

```ruby
module Humanizing
  def humanize
    self.to_s.gsub('_', ' ')
  end
end
```

One pretty common convention for monkey patching is to wrap a `CoreExtensions` namespace around any monkey patches. We can do this by putting our `Humanizing` module inside a `CoreExtensions` module.

```ruby
module CoreExtensions
  module Humanizing
    def humanize
      self.to_s.gsub('_', ' ')
    end
  end
end
```

Now to refer to the `Humanizing` module from elsewhere, we have to qualify it with the `CoreExtensions` namespace.

```ruby
String.send :include, CoreExtensions::Humanizing
```

While that may seem unpleasantly verbose, it helps to avoid naming collisions.

Now then, what should our directory/file structure look like? Here's what it looks like right now:

```shell
.
├── lib
│   ├── mutant.rb
│   ├── roster_application.rb
│   ├── string.rb
│   └── symbol.rb
└── roster.rb
```

We can do away with _lib/string.rb_ and _lib/symbol.rb_ in favor of our new module.

It's conventional to create a subdirectory of `lib` for each namespace. Within that directory, create a file for the actual module.

```shell
$ git rm lib/string.rb
$ git rm lib/symbol.rb
$ mkdir lib/core_extensions
$ touch lib/core_extensions/humanizing.rb
```

Now our tree looks like this:

```shell
.
├── lib
│   ├── core_extensions
│   │   └── humanizing.rb
│   ├── mutant.rb
│   └── roster_application.rb
└── roster.rb
```

Put our module and submodule inside _lib/core_extensions/humanizing.rb_, along with the two lines that actually mix in the monkey patch:

_lib/core_extensions/humanizing.rb_
```ruby
module CoreExtensions
  module Humanizing
    def humanize
      self.to_s.gsub('_', ' ')
    end
  end
end

String.send :include, CoreExtensions::Humanizing
Symbol.send :include, CoreExtensions::Humanizing
```

We need to update our `require`s in _roster.rb_ accordingly.

```ruby
#!/usr/bin/env ruby
require_relative 'lib/core_extensions/humanizing'
require_relative 'lib/mutant'
require_relative 'lib/roster_application'
require 'pry'
```

Now we're back in business.

### [[Next: Rubygems and Bundler|MR15 Rubygems Bundler]]
