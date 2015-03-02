#### Grunt Path

Find where grunt is in the Terminal:

    $ which grunt
    /usr/local/bin/grunt

Add `/usr/local/bin` to Grunt Paths in the grunt-runner settings.

---

If no path is returned after the `which`, you have to install Grunt globally through [npm](http://nodejs.org/)

#### Troubleshooting

If you experience the following error and you believe you have grunt installed, it's path is correct and it runs from the command line, then try uninstalling grunt-runner, close Atom, and reinstall. 

`Uncaught BufferedProcessError: Failed to spawn command `grunt`. Make sure `grunt` is installed and on your PATH`

