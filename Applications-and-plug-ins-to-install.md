## Things to Install

For this workshop you will need to download and install the following tools before coming to the workshop.

- [Cyberduck](https://cyberduck.io)
- [MAMP](http://www.mamp.info/en/downloads/)

And if you don't have [Firefox](https://www.mozilla.org/fr/firefox/new/), install it and add the following two plugins

- [Firebug](https://www.getfirebug.com/)
- [JSONView](http://jsonview.com/)

---

## Sublime Text 3

We will be using the text editor [Sublime text 3](http://www.sublimetext.com/3) to write our programs. Another really good alternative is [Atom](https://atom.io) but the following instructions concern Sublime Text.

## Package Control

To add to the functionality of Sublime Text we will be adding other packages which are like plug-ins. In order to do this we will need to install [Package Control](https://packagecontrol.io/installation). Follow the simple instruction for **Sublime Text 3**. Once you have that installed you should be able to call the Package Control by the following shortcuts.

- **ctrl+shift+p** (Win, Linux) or **cmd+shift+p** (OS X)

In the text field type :

- **Package Control: Install Package**

Press return and another text field will appear. In it you can enter the following names of the packages we are going to install (one at a time, you will have to repeat the procedure).

## Packages to install

[SideBarEnhancements](https://github.com/titoBouzout/SideBarEnhancements)
- Provides enhancements to the operations on Sidebar of Files and Folders for Sublime Text.

[SublimeCodeIntel](https://github.com/SublimeCodeIntel/SublimeCodeIntel)
- autocomplete engine

[SublimeLinter](http://www.sublimelinter.com/en/latest/)
- A linter is used to find code that doesn't correspond to certain style guidelines. They can also be used as simple debuggers for common errors.

[SublimeLinter-jshint](https://github.com/SublimeCodeIntel/SublimeCodeIntel)

To install the JavaScript Linter first you need to do the following things :

- Install [node.js](http://nodejs.org/download/)
- Open the command line
	- (Mac) Open the application **Terminal**
	- (Windows) Start button > All Programs > Accessories, > Command Prompt
- To install `jshint` you need to type the following in the command line :

```
	npm install -g jshint
```

Now you can install SublimeLinter-jshint by redoing **cmd+shift+p** (OS X) and then typing **Package Control: Install Package**

In the text field type **SublimeLinter-jshint**

Now you should have a robust error checker which will be very useful later on.

## Sublime Shortcuts
- ctrl + shift + p - package control
- cmd + p
	- @  lists methods
	- :	 line num
- ctrl + cmd + p - switcher entre projets
- cmd + / - avec/sans commentaires
- ctrl + cmd + up - déplacer ligne vers le haut
- ctrl + cmd + down - déplacer ligne vers le bas
- cmd + numéro - aller à un onglet
- shift + cmd + f - rechercher danstout le projet
- cmd + d selectionner toutes les occurences d'un mot
- cmd + ctrl + g - selectionner et modifier toutes les occurences d'un mot
