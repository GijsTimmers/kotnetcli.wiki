*Dumping some work-in-progress thoughts; I'll continue working on it in February as I should have no time now :p*

*work in progress: feel free to open an issue to discuss ideas / irregularities / enhancements*

This page gives an overview of `kotnetcli`'s software design. It is meant as a crucial guideline for developers. The software design focuses on extensibility and elegance to help developers understand, extend and maintain the code.

## Overview

`kotnetcli` has been designed as a cohesive set of classes, each one focusing on its own explicit job: the UNIX philosophy - *do one thing and do it good*. This section gives an overview of all these classes.

The `python` classes are cohesively grouped into a set of files:

#### kotnetcli.py

This file contains the `main` method and bootstraps the KotNet login procedure. As indicated by its name, this class encapsulates the *command line interface*. That is to say, it is responsible for parsing the command line arguments and interpreting them to create the correct `worker` instance below.

When editing command line arguments, this is the class you should look into first. Look into the classes below when the internal behavior for the new command line option cannot be accomplished with the existing `worker` classes.

Note that This class actually defines the *front-end* user *input interface* for the `kotnetcli` application. User *output communication* on the other hand, is handled by the `communicator` class below.

#### worker.py

This file contains the `Worker` class hierarchy depicted below:

[ TODO figure of worker class hierarchy ]

As should be clear by now, `kotnetcli`'s software design is all about dividing cohesive responsibilities over different stand-alone classes. In a way, the `worker` class hierarchy is the glue that holds it all together. Indeed, the worker class encapsulates `kotnetcli`'s internal behavior. It acts as the director, who's sole job is to call the correct method of the correct class at the correct time. In other words, it encapsulates the *sequence* of `konetcli`'s actions.

As opposed to what it's name suggests, a `Worker` instance doesn't do much work. It's sole job is to command other slave-classes to do the work and report progress to the `Communicator`. It is as if it steals credit for all the work, hence the name :p

Let's give a concrete example of directing the sequence of actions. The `LoginWorker` class delegates `kotnetcli`'s login procedure to a `KotnetLoginBrowser` class: connect to `netlogin.kuleuven.be`, kies kuleuven, input credentials, parse result. Moreover, in between these method calls and in case of failure, it notifies a `Communicator` instance of the progress.

TODO: overview of all communicator subclasses with short description + show how combining them can create the desired behavior (e.g. force login)


#### browser.py

The `Browser` class hierarchy is the real workhorse of the `kotnetcli` application.

#### credentials.py

Safety first: we'll store your login settings safely in your operating system's keyring;

#### communicator.py

a pluggable visualisation system for everyones needs.

## A crash-course to extending `kotnetcli`

This section sketches the actions needed to implement a common `kotnetcli` extension nice and fine. It is intended to help developers avoid common pitfalls and to keep the code clean and uniform.

### Writing a new `Communicator` class

### Adding a new command line option

### Writing an input GUI

### Writing a new parser
