[Here](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server) is the location of the web client GitHub.

The web client uses:
* [Flask](http://flask.pocoo.org/).  Python is used for the server based routing and database lookups.
* [Bootstrap 4](https://getbootstrap.com/).  Bootstrap 4 is a widely used framework that makes it much easier to build compelling web pages.
* [svgo-osx](https://github.com/svg/svgo-osx-folder-action) to compress svg files.  There is probably a nicer way to integrate into a workflow.  We found dropping the files into a folder to work for us.
* [Google Place Autocomplete API](https://developers.google.com/maps/documentation/javascript/examples/places-autocomplete) to autocomplete an address when the player is creating a new account.