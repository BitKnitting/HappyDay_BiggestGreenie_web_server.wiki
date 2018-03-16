We use Gulp to automate areas of our workflow.  We are new to Gulp.  
# Setting Up Gulp
Gulp is a Node.js technology.  
* Install node
  * check if node is already installed
```
$ which node
/usr/local/bin/node
```
* Install npm (node package manager)
  * check if npm is already installed:
```
$ which npm
/usr/local/bin/npm
```
* Create a package.json file that lists the project's Node dependencies:
  * Make sure you are in the project folder
  * Run the command: ```$ npm init```
* Install Gulp into the project's development dependencies: ```$ npm install gulp --save-dev```
* Install Gulp globally: ```$ npm install -g gulp```
* Create the [gulp.js](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/gulpfile.js) file in your editor (we use Atom).
  
Now create and run gulp tasks...
