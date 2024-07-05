:warn: not finished
# Plugin Creation

Here's a quick intro to plugin creation

## Basic Files

Your plugin must have these 3 files:
- main.scss: the main stylesheet, it's the connection between the Pit and your plugin
- info.json: the manifest, it resumes your plugin to Pulp
- main.js: 
The recommended file structure:

```
./README.md
./info.json
./main.scss
./compoments/

```

### Info.JSON

This contain all the info the system should know about your plugin. 
Its fields are:

- name: The snake-cased name of your plugin
- description: A short explanation of what it does
- author: Your username in Github
- version: The hash of the last commit

### Main

This is the file that connects the plugin to Pulp. It should import all your compoments

### Components

That is where all .scss files/compoments are stored

## See also

- [[Pulp section|Pulp]]
- [[Seed section|Seed]]
