#### Grunt Path

Find where grunt is in the Terminal:

    $ which grunt
    /usr/local/bin/grunt

Add `/usr/local/bin` to Grunt Paths in the grunt-runner settings.

---

If no path is returned after the `which`, you have to install Grunt globally through [npm](http://nodejs.org/)

#### Troubleshooting For Yosemite (OS X 10.10)

If _not_ launched from command-line Atom currently has a bug where it's unable to loads OS X's PATH due to a change in the way Yosemite functions.

You may receive the following error:

`Uncaught BufferedProcessError: Failed to spawn command grunt. Make sure grunt is installed and on your PATH`

One workaround is to add the following line: 

process.env.PATH = ["/usr/local/bin", process.env.PATH].join(":")

To the file:

~/.atom/init.coffee

Note: replace "/usr/local/bin" with your actual PATH

https://github.com/AtomLinter/Linter/issues/150
https://github.com/atom/atom-shell/issues/550#issuecomment-57195241