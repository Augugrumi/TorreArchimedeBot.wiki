# Setting up the dev environment

## Python version
TorreArchimedeBot runs on Python3.6, and other version won't be supported at
the moment, mainly because of time costraints.

## TorreArchimedeBot and Docker
The TorreArchimedeBot development is based on Docker. This ensures that any
developer working on this project has the same python version with the same
configuration, eliminating the possibility of hard-to-debug-errors based on the
developer system.

If you have not hear about Docker yet you should
[check it out](https://docker.com) first, and then continue the reading of this
wiki.

### How to build the bot
Building the bot it's an easy process that require only one command. From your
operating system, open a terminal, and, with docker installed, type:
```sh
docker build -t torrearchimedebot .
```
This command will launch Docker that will build an image, automatically
downloading all the dependences needed for the bot in order to run.

### How to launch the bot
There are different ways to launch the bot: this first one (and the simpliest)
is to launch it directly using Docker, and the second one instead is using
docker-compose.
