# Bacuri - Custom Framework 

## What is this? 🤔 
Bacuri is a framework focused on Semantic HTML customizable with a plugin system. It is divided by two complementary parts:

1. **The Pit**: is an amount of Sass classes that customizes basic things and sets a color scheme. Some classes are meant to be used for a specific HTML tag, and some are for generic purposes.
2. **The Pulp**: is the plugin system, designed to expand the framework capabilities. As the name suggests, it revolves the pit with more customizations.

## Quick Start 🚀 
You can download using the Node.js package manager of your choice. For example:

- NPM
```bash
$ npm install bacuri
```
- Yarn
```bash
$ yarn add bacuri
```
### Styling with
Following Semantic HTML concepts, the basic layout is nav + main + footer(as shown bellow)

```html
<body>
  <nav class="nav-bar">
    <!-- the navbar -->
  </nav>
  <main class="main-content">
    <!-- the main container -->
  </main>
  <footer class="footer-section">
    <!-- footer content -->
  </footer>
</body>
```

Since these tags are flexbox containers, the section and span tags can be used as a grid container

```html
<section class="grid-container">
   <span class="cols-1"></span>
   <span class="cols-2"></span>
   <span class="cols-3"></span>
</section>
``` 

### Expanding it
After the download finishes, you will need to create the files for plugin management. The system is already installed in your machine, so just run the following:
```bash
$ pulp -i
```

And for install any plugin, just run this command:
```bash
$ pulp -a author/plugin-name
```

To remove it, just type the plugin name:
```bash
$ pulp -r plugin-name
```

## This is it? 😞 
Of course not. 
- Read [the Pit section](https://github.com/luigi-ms/bacuri-framework/wiki/Pit) if you want to know which tags are currently stylized.
- See [the Pulp section](https://github.com/luigi-ms/bacuri-framework/wiki/Pulp) for a better understading of the plugin system
- And if you are interested in create your own plugin, [the Plugin Creation section](https://github.com/luigi-ms/bacuri-framework/wiki/Plugin-creation) have a tutorial for you.

Thanks for reading!