### Link
https://nodejs.org/en/download/

### Command line
node -v

### Move to project folder
npm init

### package.json
<pre>
{	
  "name": "demo",	
  "version": "1.0.0",	
  "description": "",	
  "main": "gulpfile.js",	
  "scripts": {	
    "test": "echo \"test"	
  },	
  "author": "",	
  "license": "ISC",	
}	
</pre>

### Command line
npm install -global gulp
`package.json`
<pre>
{	
  …	
  "devDependencies": {	
    "gulp": "lastest",	
    "gulp-sass": "lastest"	
  }	
}	
</pre>

### Create gulpfile.js
<pre>
// Sass configuration		
var gulp = require('gulp');		
var sass = require('gulp-sass');		
		
gulp.task('sass', function(cb) {		
	gulp.src('Stylesheets/sass/*.scss')	
		.pipe(sass())
		.pipe(gulp.dest('Stylesheets/css'));
	cb();	
});		
		
gulp.task('watch', gulp.series('sass', function(cb) {		
	gulp.watch('Stylesheets/sass/*.scss', gulp.series('sass'));	
	cb();	
}));		
</pre>

### Command line
gulp watch
