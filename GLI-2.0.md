# Roadmap for 2.0

## New Features

### Allow for subcommands 

Issue: [#22][issue22]
Spec: [[GLI Subcommand Support]]
Status: In progress

### Get all the magic that `OptionParser` brings

Issue [#32][issue32]
Status: **DONE**

Notes:

* Uses `OptionParser` to parse command line
* Type Conversions can be done
* New type conversions can be added via new `accept` DSL method
* Validations can be done via new `:must_match` keyword to `flag`.  This can take a `Regexp`, `Hash`, or `Array`, just as with `OptionParser`

### Scaffold includes Aruba-powered Acceptance tests

Issue: [#44][issue44]
Status: Not started


## DSL improvements

### `Hash`-based option declaration

Status: **DONE*

Both `switch` and `flag` take options in `Hash` form.  This was added to accomodate new features, but the existing features can be specified this way and mixed with the old way to create whatever is most readable.

```ruby
switch :g, :desc => 'Act Globally',

desc 'Format to use'
flag [:f,:format], :must_match => ['csv','pretty','json'], :default_value => 'csv'
```

### Explicit documentation of arguments

`arg_name` for commands is somewhat weak.  It would be better to allow for clear documentation, possibly even type conversions

Issue: [#12][issue12]
Status: Not Started

### Don't include the universe into `Object`

The way in which the DSL is created and implemented in the `GLI` module is problematic.  As identified in [#66][issue66], this adds all GLI methods to `Object`.  Most of the time, this is OK, but the user had no way to avoid that given how poorly it was implemented.

Now, most of the DSL is in `GLI::DSL` and the "stuff you include in your executable" is in `GLI::App` which *does not* `extend self`, giving us more flexibility.

### Allow cleaner separation of Command implementations

Issues [#55][issue55] and [#56][issue56] deal with this.  Not sure if they need to be part of 2.0 or not

## Integrate with `methadone`

### Include `Methadone::CLILogging`

Issue: [#67][issue67]


[issue12]: https://github.com/davetron5000/gli/issues#issue/12
[issue18]: https://github.com/davetron5000/gli/issues#issue/18
[issue22]: https://github.com/davetron5000/gli/issues#issue/22
[issue32]: https://github.com/davetron5000/gli/issues#issue/32
[issue30]: https://github.com/davetron5000/gli/issues#issue/30
[issue55]: https://github.com/davetron5000/gli/issues#issue/55
[issue56]: https://github.com/davetron5000/gli/issues#issue/56
[issue66]: https://github.com/davetron5000/gli/issues#issue/66 
[issue67]: https://github.com/davetron5000/gli/issues#issue/67
[issue44]: https://github.com/davetron5000/gli/issues#issue/44
[methadone]: https://github.com/davetron5000/methadone
[aruba]: https://github.com/aslakhellesoy/aruba
