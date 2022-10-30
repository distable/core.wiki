# Anatomy

Plugins are python packages. Here is the structure of a python 

The root directory decides its plugin ID. Remark: if the name ends with `_plugin`, it will be stripped and ignored.
* `__init__.py` is necessary as it is a python package.
* `__install__.py` run your installations in here using `installing.py`
* `requirements.txt` your plugin's python requirements
* `MyPlugin` contains our plugin class.

See the [`Plugin`](https://github.com/distable/core/blob/master/src_core/plugins.py#L99) class for its documentation, there is some basic stuff you can override.

See the example below to implement a job

TODO


# Creating a plugin

Copy-paste the `src_plugins/.plugin_template` and rename the plugin class and files. We will have a shell command to do this later.
