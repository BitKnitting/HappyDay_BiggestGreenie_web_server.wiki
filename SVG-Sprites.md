To minimize the number of http requests, we put SVG files into one sprite file then inject the sprite file into the web page that uses the svg.  [The gulp file we created](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/gulpfile.js) to do this task is based on Tyler Smith's article [_Using gulp-svgstore with Angular_](https://medium.com/@tsmith18256/using-gulp-svgstore-with-angular-2-db4d282dacb8)
```
gulp.task('svgstore', function() {
  var svgs = gulp
    .src('static/img/svg/*.svg')
```
Read all svg files in the project's static/img/svg folder.
```
    .pipe(debug())
```
List what files have been read.
    .pipe(svgstore({
      inlineSvg: true
    }));
