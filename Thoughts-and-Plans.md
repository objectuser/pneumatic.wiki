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

## Consistent DSL

There are areas where enabling Spring beans for extension is important. The DSL needs to be reviewed for these areas and Spring bean usage enabled.