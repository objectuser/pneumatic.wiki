# Pneumatic.IO Thoughts and Plans

I'm not quite ready for a road map yet, but it's on my mind.

In the mean time, these are the things I think need focus.

## Error Handling

Each filter should validate its contents before it starts running. If a validation error occurs, Pneumatic should not start, but display a reasonable error and exit.

During execution, if a filter encounters an error, it should use a rejection policy to reject the record associated with an error.

Goals would be:
* Avoid starting a job that has no chance of running successfully
* Avoid handing a job due to an error in a particular record
* Exit gracefully when appropriate
* Provide the developer sufficient information to fix the job

## Reference Guide

This is in development in the pneumatic-docs project.

## Quick Start Guide

* Publish to Maven Central
* Use Gradle as a launch tool?
** gradle build runMyJob

## DSL

### Consistency

There are areas where enabling Spring beans for extension is important. The DSL needs to be reviewed for these areas and Spring bean usage enabled.

### Alternatives

Alternatives to the current XML-based DSL will be explored. Two options are:
* A GUI to make Pneumatic.IO more approachable to traditional ETL developers
* Groovy to make Pneumatic.IO more powerful for advanced users (this is purely speculative)

## Additional Filters

1. Splitter - split a single input to multiple outputs based on arbitrary criteria
    - the transformer already allows for this, but it is more complex than necessary for this goal
1. Schema validator - validate a record based on a schema
    - this may allow some of the validations provided by existing filters to be factored out and simplified
1. Rule validator - support validating records according to rules
    - support data quality
    - arbitrary validations