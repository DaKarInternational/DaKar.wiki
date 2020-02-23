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

In our configuration, we defined many jobs : 
* build
Checkout the project and build it

* build-skiptest
Do the same as "build" but skipping the test while building

* maven-deploy
Deploy artifact on remote repository skipping test

* docker-build-push
Create docker image and push it on remote repository

* ssh-deploy-in-vps
Deploy the application on the server

* build-and-push-testdb
Create docker image for test environment and push it on repository

* run-test-db
Get the docker image for test environment and launch it




The first one is called "build".
In a job, there are a set of keywords that you can fill.
In the "build" job, we have 


