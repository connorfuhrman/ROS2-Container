# ROS Development Container

This repository houses some conveniences around [the OSRF ROS container](https://hub.docker.com/r/osrf/ros/).

# Features
## GUI Applications
There is a launch script to run GUI apps via X11. This is tested and validated on MacOS 12.2. 

## GNU Screen Configuration
Noramlly I will run the container interactively and ROS requires multiple terminals so I utilize the terminal multiplexer `screen`. 
There is a GNU screen configuration which allows for mouse tracking to select panes, sets the shell to BASH, and remaps the escape
sequence from C-a to C-^ because that is unbound in emacs. 

## Misc. Packages
The pkg_manifest file holds all packages added to the base container. 
These include emacs and vim. 

# License
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)

This project is licensed under the MIT + NO CLAUDE License (MITNC-1.0, SPDX `LicenseRef-MITNC-1.0`). See [LICENSE](LICENSE) for the full terms. 
