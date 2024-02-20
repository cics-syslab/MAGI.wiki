In the MAGI ecosystem, addons refer to a collective term encompassing both modules and plugins. These addons are
designed to extend the functionality of the MAGI framework, providing instructors and students with additional tools and
features tailored to specific educational objectives.

## Modules

Modules are designed to focus on specific programming concepts or problem sets, offering a concentrated approach to each
project topic. For instance, a module might be dedicated to a C programming assignment that emphasizes client-server
socket connections. It's important to note that only one module can be active in a project at any given time.

### List of Available Modules

- **[Client Server Socket](https://github.com/cics-syslab/MAGI/blob/main/modules/ClientServerSocket/README.MD)**: This
  module focuses on teaching networking concepts through the development of a client-server application using socket
  programming. Students are tasked with implementing a client in C that interacts with a server, establishing
  connections, performing handshakes, and solving server-sent questions. The module provides a practical experience in
  network programming and a deep understanding of client-server architecture.

<!-- Intentionally commented out as per guidelines
- [Thread Project Engine](https://github.com/nightdawnex/gsgen/tree/main/modules/ThreadingProjectEngine): A module aimed at teaching threading and concurrency in programming. Students will learn how to manage multiple threads within an application, ensuring efficient execution and synchronization.
-->

## Plugins

Plugins are designed to enhance the overall capabilities of the MAGI framework without being confined to specific
topics. They provide additional functionality across a variety of projects, extending the framework's utility beyond its
core offerings. Plugins can introduce new features or tools that complement and augment the learning and development
process within the MAGI environment.

### List of Available Plugins

<!-- - **[Plugin Name Placeholder]**: This is a placeholder for plugin descriptions. As specific plugins become available, they will be listed here with a brief description of their functionality and intended use case. -->

## Specification

An Addon in this project must adhere to the following structure:

- The Addon must be contained within a directory. The directory name and the class name of the Addon must be identical.
- The Addon directory must contain an `__init__.py` file. This file must import the Addon class so it can be recognized
  by the system.
- The Addon directory must contain an `info.yaml` file at its root. This file contains information about the Addon.

```
MyAddon/ 
│ 
├── __init__.py 
├── info.yaml 
└── my_addon.py
```

In __init__.py:

```python
from .my_addon import MyAddon

```

In my_addon.py:

```
class MyAddon:
    # Addon code goes here
```

In info.yaml:

```
name: My Addon
version: 1.0.0
description: This is my addon.
```

## Developing an Add-on




