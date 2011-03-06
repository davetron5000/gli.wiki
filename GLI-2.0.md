Ruminations for large changes that would warrant a 2.0 version.

I think there's two main changes that would be a lot better for GLI, in the long term, however these are likely to change the command line syntax of GLI-powered apps in a way that's not backwards compatible.  Plus, they represent some more major changes to the DSL that might be difficult to make backwards compatible.  Finally, there's a few other infranstructure things needed to support the easy creation and testing of these features.

## Main New Features

### Allow for subcommands 

Issue: [#22][issue22]

The more command suite interfaces I look at, the more it seems like this is going to be useful.  This lets us create commands like `git remote` that take subcommands.  I'm not 100% sure what the DSL syntax would be like, nor am I sure how the options might apply (e.g. does each subcommand have options, or are they all part of the main command?)


### Allow flexibility with where flags/switches go

Issue: [#18][issue18]

After watching a few people use GLI-based apps for the first time, it's clear that some expect a command like `gli init foo bar --notest` to work (currently GLI would require `gli init --notest foo bar`).  I, myself, have attempted this before.  What's not clear to me is exactly how this will work; for example, do the options specified *after* the arguments apply to the command, or globally?

## Infrastructure Changes

### Use `OptionParser` instead of my hand-jammed CLI parser

Issue: [#32][issue32]

This would standardize the parsing and possibly change what syntax is accepted; I didn't understand `OptionParser` at the time I created GLI, but I think using it is not only possible, but desired

### Better Testing for the CLI

Issue: [#30][issue30]

I've made enough mistakes in adding features that passed all existing tests, with 100% coverage, but the CLI didn't work right.  There needs to be a better test infrastructure, possibly based on [aruba][aruba], and possibly including a more sophisticated GLI-powered app to run tests against than the `gli` application itself.

[issue18]: https://github.com/davetron5000/gli/issues#issue/18
[issue22]: https://github.com/davetron5000/gli/issues#issue/22
[issue32]: https://github.com/davetron5000/gli/issues#issue/32
[issue30]: https://github.com/davetron5000/gli/issues#issue/30
[aruba]: https://github.com/aslakhellesoy/aruba