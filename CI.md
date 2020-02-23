# Tool

Circle CI

# How does it work?

On the project there is a folder called ".circleci".
Inside there are four files : 
## config.yml

I contains the configuration used by circleci
We have two main parts which are jobs and workflows.
## Jobs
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

Here are some keywords definitions:

* machine true => https://circleci.com/docs/2.0/executor-types/#using-machine
* checkout => checkout the project
* mvn dependency:go-offline => The go-offline goal of the Maven Dependency plugin downloads all the required dependencies and plugins for the project, based on the pom file.
* -DcreateChecksum=true => https://maven.apache.org/plugins-archives/maven-install-plugin-2.3.1/examples/installing-checksums.html
* persist_to_workspace => https://circleci.com/docs/2.0/configuration-reference/#persist_to_workspace
* store_artifacts => https://circleci.com/docs/2.0/artifacts/
* attach_workspace => https://circleci.com/docs/2.0/configuration-reference/#attach_workspace
* setup_remote_workspace => https://circleci.com/docs/2.0/building-docker-images/
* -oStrictHostKeyChecking=no => Skip host key validation
* add_ssh_keys => https://circleci.com/docs/2.0/add-ssh-key/

## Workflows
A workflow is a list of jobs that will be executed

In our configuration, we defined many workflows, you can know what they do following the description of the jobs below.

Here are some keywords definitions:

* type: approval => needs a manual action to launch the job

* requires => requires something to launch the job
