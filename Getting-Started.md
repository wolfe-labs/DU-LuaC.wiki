Hello and welcome to the Lua CLI for Dual Universe!

This small guide is intended to help you getting started with the CLI and create a simple "hello world" project.

## Pre-Requisites

As the CLI is built using Node.js and JavaScript, you will need to install it on your system. You can download it [on the official Node.js website](https://nodejs.org/en/), the LTS version is good enough.

You might also want to check if your system has Git installed, this is required for things such as importing projects from GitHub. It can be obtained for all major systems (including Windows) on [Git's official website](https://git-scm.com/downloads).

## Installation

To install the compiler, run the command `npm i -g @wolfe-labs/du-luac`, it will install the CLI into your global NPM environment and the command `du-lua` will become available everywhere on your operating system.

### Experimenting Development Versions

To try out a development version that is not on NPM, you can install directly from Git, by running the command `npm i -g https://github.com/wolfe-labs/DU-LuaC.git`. This can be appended with a hash and the desired branch name, for example: `#feature/autoconf`.

Be wary that you **will** end up encountering incomplete stuff and bugs when doing this, so this is not very recommended for working with production projects.

## Creating Your First Project

To create a new project, you can run `du-lua create hello-world`, this will do two steps:
1. Create a new directory "hello-world"
2. Initialize a new project using `du-lua init` inside that directory

You can follow the on-screen prompt to set-up your project's name, description, source and output directories, and also pre-configure it with default entry-points and build targets.

After completed, your directory will have a *project.json* file and a pre-configured *.gitignore*. If you opted for the default entry-point and build target, you should also have a source directory with the *main.lua* file connected to the *main* entry-point.

You can start writing your code into the *main.lua* file, by default it comes with some code to dump all connected elements.

## Building Your Project

To build your project, along with all of its entry-points and build targets, run the command `du-lua build`.

Optionally, you can copy the resulting JSON automatic configuration into your system's clipboard by adding the `--copy=target/build`, where *target* is the build target name and *build* is the entry-point name. You can also completely omit the build target and only include the build name, in that case, you can do it with just `--copy=build`.