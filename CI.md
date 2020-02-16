# Tool

Circle CI

# How does it work?

On the project there is a folder called ".circleci".
Inside there are four files : 
## config.yml

I contains the configuration used by circleci
We have two main parts which are jobs and workflows.
* Jobs
A job is a list of steps that will be run to build something.

In our configuration, we defined many jobs. The first one is called "build".
In a job, there are a set of keywords that you can fill.
In the "build" job, we have 
