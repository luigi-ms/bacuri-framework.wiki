# The Pulp - the plugin system

## Introduction
Pulp is a CLI plugin management system written in Typescript.
The system runs as a terminal program, reading arguments passed in the command line.
The options available can be shown running the helper like ```pulp -h```.

## Initialize
First things first, you need to initialize the system by running ```pulp -i```.
After that the framework is ready for managing plugins.

## Installing and saving a plugin
After choosing which one to use, run the installer option, and after downloaded save the plugin in the internal database:

```bash
$ pulp -a author/plugin-name
```

```bash
$ pulp -s plugin-name
```

## Updating
To perform an update, just run the following:

```bash
$ pulp -u plugin-name
```

## Remove 
To remove from the system:

```bash
$ pulp -r plugin-name
```

## See also

- [[Plugin Creation|plugincreation]]
- [[Seed section|Seed]]
