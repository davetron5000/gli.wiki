# Example

This example demonstrates most of the features of GLI.  We'll walk through `gli` itself, explaining things along the way

The following sets you up to use the DSL that GLI defines:

```ruby
    #!/usr/bin/ruby
    $: << File.expand_path(File.dirname(File.realpath(__FILE__)) + '/../lib') 

    require 'gli'
    require 'gli_version'

    include GLI
```

The following sets the version of your application for exposure in the default `help` subcommand (the VERSION constant was created by the scaffolding):

```ruby
    version GLI::VERSION
```

The following sets a description of your program.  This can be as long as you want.

```ruby
    program_description 'Support program for bootstrapping GLI-based programs'
```

The following sets a config file for your program.  The config file can be used to store default values for command line options and command-specific options on a per-user (or per-site) basis.  The format is YAML-based.  Using an absolute path will result in the configuraiton file being located there.  Without an absolute path, the file will be located relative to the current user's home directory (which is what is being done here).

```ruby
    config_file '.glirc'
```

The following describes a command line switch "-n" that is global to all commands and specified before the command name on the command line.

```ruby
    desc 'Dry run; don\'t change the disk'
    switch :n
```

The following describes a command line flag that is global and has a default value of '`.`' (in GLI parlance, a "flag" is a command line switch that takes an option).  It also specifies a short and long description of its argument.  This is used to print command line help and to generate rdoc documentation.  Note that we have specified two different aliases for this flag.  `-r` (because it is listed first) is the default one and `--root` (note two-dash syntax) is also supported.  This means that `-r some_dir` and `--root=some_dir` mean the same thing to the application, but that your code should look for `:r`.

```ruby
    desc 'Root dir in which to create project'
    long_desc 'This is the location where your project ill be created.  A subdirectory named for your project will be created here, and THAT directory will contain the generated files'
    default_value '.'
    arg_name 'root_dir'
    flag [:r,:root]
```

Next, we specify a command.  Inside the block we can use the same sorts of things as we did above to define flags and switches specific to the command.  These must come after the command name.  Also note that we use `arg_name` here to describe the arguments this command accepts.

```ruby
    desc 'Create a new GLI-based project'
    arg_name 'project_name [command[ command]*]'
    command [:init,:scaffold] do |c|

      c.desc 'Create an ext dir'
      c.switch [:e,:ext]

      c.desc 'Overwrite/ignore existing files and directories'
      c.switch [:force]
```

Next, while we are still inside the `command` block, we specify the actual code to execute when the command is chosen by the user.  We define a block that will be given the global options (as a Hash), the command-specific options (as a Hash) and the command line arguments.  The hashes keys are symbols based upon the switches and flags.  For a switch or flag named "-r", we would use `:r`.  Note that if you gave multiple values for one flag, e.g. `flag [:f,:force]` then both `:f` and `:force` would be set to the same value; this lets you use more readable keynames in your code when parsing options, but still provide terse flags to the user.

```ruby
      c.action do |global_options,options,args|
        if args.length < 1
          raise 'You must specify the name of your project'
        end
        Scaffold.create_scaffold(global_options[:r],
                                 !options[:notest],
                                 options[:e],
                                 args[0],
                                 args[1..-1],
                                 options[:force],
                                 global_options[:n])
      end
    end
```

You can also specify some global code to run before, after and on errors:

```ruby
    pre do |global_options,command,options,args|
      puts "After parsing, but before #{command.name} is run"
      return true
      # return false if we want to skip command execution for some reason,
      # such as some global precondition not having been met
    end

    post do |global_options,command,options,args|
      puts "After successful execution of #{command.name}"
    end

    on_error do |ex|
      puts "We got an error"
      return true    # does the standard error handling code
      # return false # this would skip standard error handling code
    end
```

Now, we run the program using the arguments the user provided on the command line.  Note that we exit with whatever GLI's `run` routine returns.  This allows our program to exit nonzero if something went wrong.  See [[Error Handling]] for more info.

```ruby
    exit run(ARGV)
```

Note that by using `gli init` you can create a shell with all of this already there for you.

