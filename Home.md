# Technical Introduction

stable-core implements a plugin manager to implement functionalities and AI models into a job pipeline.

# Server

The core can launch a flask-socketio server to allow clients to connect to it.

Please see [src_core/server.py](https://github.com/distable/core/blob/master/src_core/server.py#L25) for the API currently.


# Shell

A shell allows using stable-core in the CLI by sending commands to it.

A command is automatically created for each job