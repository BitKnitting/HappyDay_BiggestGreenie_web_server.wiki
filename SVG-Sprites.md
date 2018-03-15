To minimize the number of http requests and reduce file size, we put SVG files into one sprite file then inject the sprite file into the web page that uses the svg.  [The gulp file we created](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/gulpfile.js) to do this task is based on Tyler Smith's article [_Using gulp-svgstore with Angular_](https://medium.com/@tsmith18256/using-gulp-svgstore-with-angular-2-db4d282dacb8)
```
gulp.task('svgstore', function() {
  var svgs = gulp
    .src('static/img/svg/*.svg')
```
Read all svg files in the project's static/img/svg folder into a node stream.
```
    .pipe(debug())
```
Pipe the stream of svg files into the debug module to list the files that have been read.  This is an optional step.
```
    .pipe(svgmin())
```
Pipe the stream into the svgmin module to use svgo compression on the files.
```
    .pipe(svgstore({
      inlineSvg: true
    }));
```
Pipe the stream into the svgstore to create a stream that is one file.
    .pipe(svgstore({
      inlineSvg: true
    }));
