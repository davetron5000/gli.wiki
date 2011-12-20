Per issue [#22][issue22], GLI should get subcommand support.

There's a few issues with how this would work.  Let's consider a task-management app that allows you to primarily manage tasks, but also has contexts, which represent a context for a task, such as "work" or "home".  You might use the app like this:

```
$ todo list
1 - Take out trash @home
2 - Rake Leaves @home
3 - Get DB Access @work
$ todo list tasks
1 - Take out trash @home
2 - Rake Leaves @home
3 - Get DB Access @work
$ todo list contexts
@home
@work
$ todo new 
usage: todo new task "New Task Name"
       todo new context @newcontext
```

Setting aside options, we'll note a few things here:
* `todo list` does something without a subcommand, whereas `todo new` does not
* `todo new` gives us an overview of what we're missing

The GLI code to do this is:

```ruby
desc "List things, such as tasks or contexts"
command [:list,:ls] do |c|
  c.desc "List tasks"
  c.command :tasks do |tasks|
    tasks.action do |global,options,args|
    end
  end

  c.desc "List contexts"
  c.command :contexts do |contexts|
    contexts.action do |global,options,args|
    end
  end

  c.action do |global,options,args|
    # What goes here?  
  end
end

desc "Create a new task or context"
command [:create,:new] do |c|
  c.desc "Make a new task"
  c.command :tasks do |tasks|
    tasks.action do |global,options,args|
    end
  end

  c.desc "Make a new context"
  c.command :contexts do |contexts|
    contexts.action do |global,options,args|
    end
  end
end
```

We need:

* Ability to indicate the default subcommand
* Ability to override the default subcommand and do something else
* A much more sophisticated help system

Now, let's tackle options.  Allowing each subcommand to have their own namespace of options is going to be complex to build and complex to understand; I don't think that a developer will actually want this.  What they *will* want is to have the help indicate which options go with which subcommands.  This will mostly be a task for the help system.

[issue22]: https://github.com/davetron5000/gli/issues#issue/22

# Help System

The main issue with making this work is making sure the help system is good.  I think the current command help system is not going to cut it with subcommands.  It might time to move to the more git-like man-page style help, e.g.:

```
NAME
    todo list

SYNOPSIS
    todo list -l
    todo list [-c] [-s SORT] tasks
    todo list contexts

DESCRIPTION
    List things from the tasklist

OPTIONS
    -l, --long 
        List in long form

COMMANDS
    With no command, lists tasks.

    tasks
        Lists the tasks in your task list
        -c, --completed  - show completed tasks as well
        -s, --sort=ORDER - order tasks, one of time, name, status

    contexts
        Lists the contexts available in your task list
        
````

This does break down if we have sub-subcommands, but this seems somewhat more rare.  Still, the structure is somewhat recursive and it could still work.

This will complicate the command-specific help system, since we probably want to maintain the existing format for non-subcommands.  Or do we?  We could change around the entire help system to be more "man" like.

