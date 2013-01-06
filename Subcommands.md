GLI2 added subcommand support.  This allows you to have deeply nested commands beyond the initial one, e.g. to implement something like `git remote add`.

Adding this creates some complexity and nuances to how your app behaves and how you declare your UI.  The design was intended to make obvious patterns simple, but have some flexibility for more complex UIs.

## Basics

Before GLI2, a call to `command` took a block, and inside this block you could only declare flags, switches, and the action block:

```ruby
desc "adds a remote repo to your local config"
command :remote_add do |c|
  c.flag :flag
  c.switch :verbose
  c.action do |global_options,options,args|
    # ... logic here
  end
end
```

The most basic way to add subcommands in a GLI2-powered app is to use `command` inside an existing `command` block.

```ruby
command :remote do |c|
  c.desc "adds a remote repo to your local config"
  c.command :add do |add|
    add.action do |global_options,options,args|
      # ... logic here
    end
  end
end
```

You can nest this as many times deep as you like:


```ruby
command :remote do |c|
  c.command :repo do |repo|
    repo.desc "adds a remote repo to your local config"
    repo.command :add do |add|
      add.action do |global_options,options,args|
        # ... logic here
      end
    end
  end
end
```

If you are just using subcommands as namespaces, and have few or no command line options, this is all you need to know.

The code/UI can get tricky in the following situations:
* You want to choose a default subcommand to execute when the user omits in on the command-line (e.g what should `git remote` do?)
* You want to use commands and non-leaf subcommands as actions in their own right, not just as namespaces.
* You have a lot of options between subcommands that share the same name


