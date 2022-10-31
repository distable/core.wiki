# Technical Details

stable-core implements a plugin manager to implement functionalities and AI models into a job pipeline.

## Server

The core can launch a flask-socketio server to allow clients to connect to it.

Please see [src_core/server.py](https://github.com/distable/core/blob/master/src_core/server.py#L25) for the API currently.


## Shell

A shell allows using stable-core in the CLI by sending commands to it.

* A command is automatically created for each job.
* Type `help` to see all the available commands, or `help <command>` to see information about a particular command.
* Job parameters are entered like this `txt2img prompt="My prompt" cfg=9 sampler='dpm2'`

## Jobs

Plugins implement jobs into the system which can be executed as part of a queue.

## Sessions

Sessions help to organize job outputs and act as a base for a workspace or project system.

Sessions can be

* Any folder opened as a session.
* Created from the current timestamp.
* Created from an existing image
* Manually created by the user