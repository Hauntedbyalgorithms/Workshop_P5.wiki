## Applications and plug-ins to install

For this workshop you will need to download and **install the following tools before coming to the workshop**.

- [Cyberduck](https://cyberduck.io)
- [MAMP](http://www.mamp.info/en/downloads/)

And if you don't have [Firefox](https://www.mozilla.org/fr/firefox/new/), install it and add the following two plugins

- [Firebug](https://www.getfirebug.com/)
- [JSONView](http://jsonview.com/)

---

## Sublime Text 3

We will be using the text editor [Sublime text 3](http://www.sublimetext.com/3) to write our programs. Another really good alternative is [Atom](https://atom.io) but the following instructions concern Sublime Text.

## Package Control

To extend the functionality of Sublime Text we will be adding other packages which are like plug-ins. In order to do this we will need to install [Package Control](https://packagecontrol.io/installation). Follow the simple instructions for **Sublime Text 3** version. Once you have that installed you should be able to call the Package Control by the following shortcuts.

- **ctrl+shift+p** (Win, Linux) or **cmd+shift+p** (OS X)

Once the the text field is visible type :

- **Package Control: Install Package**

Press return and another text field will appear. In it you can enter the following names of the packages we are going to install (one at a time, you will have to repeat the procedure).

## Packages to install

[SideBarEnhancements](https://github.com/titoBouzout/SideBarEnhancements)
- Provides additional file and folder shortcuts on the Sidebar.
- Once installed, `ctrl - click` a file of folder in the sidebar to see these additional methods.

[SublimeCodeIntel](https://github.com/SublimeCodeIntel/SublimeCodeIntel)
- Autocomplete engine

[SublimeLinter](http://www.sublimelinter.com/en/latest/)
- A linter is used to find code that doesn't correspond to certain style guidelines. We will use it for doing simple simple debugging for common errors.

**Linter**  
To install the JavaScript Linter, you need to do the following things first :

- Install [node.js](http://nodejs.org/download/)
- Open the command line
	- (Mac) Open the application **Terminal**
	- (Windows) Start button > All Programs > Accessories, > Command Prompt (cmd)
- To install `jshint` you need to type the following in the command line :

```
	npm install -g jshint
```

Now you can install [SublimeLinter-jshint](https://github.com/SublimeCodeIntel/SublimeCodeIntel) by typing **cmd+shift+p** (OS X) and then typing **Package Control: Install Package**

In the text field type **SublimeLinter-jshint**

Now you should have a robust error checker which will be very useful later on.

## Sublime Shortcuts
- `ctrl + shift + p` - Package control
- `cmd + p`
	- @  Lists methods
	- :	 Line num
- `ctrl + cmd + p` - Switch between projects
- `cmd + / -` Toggle comments
- `ctrl + cmd + up` - Move line up
- `ctrl + cmd + down` - Move line down
- `cmd + number` - Go to another tab
- `shift + cmd + f` - Search in the entire project
- `cmd + d` Select all occurences of a word
- `cmd + ctrl + g` - Select and modify all occurences of a word
