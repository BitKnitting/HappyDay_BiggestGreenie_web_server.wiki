The Raspberry Pi's job is to act as our prototype's web server.  After buying the Raspberry Pi, we installed the Raspbian OS following steps [we documented in an old(er?) blog post](https://bitknitting.wordpress.com/2017/10/17/happyday-neighbors-web-service-side-lets-give-raspberry-pi-a-twirl/).

We then set up an Atom/sshfs IDE(ishy) environment.  We're developing on a Mac.  To get sshfs working, we first installed [Fuse](https://osxfuse.github.io/).

We wanted to program the server side in Python.  The glue that binds the HTML/CSS with the backend (Python) code is [Flask](http://flask.pocoo.org/).