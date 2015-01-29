# En

All gulp configs located in <code>gulp/configs.js</code>. You can change some paths in configs, or toggle some modules, like webp module or htmlvalidator. Also you can change default browsers for autoprefixer.

Full config file.

```javascript
module.exports = {

	isProduction: false,
	jshint: true,
	// set this var to true if u wanna validate your html
	// but be carefull, it takes a lot of compilation tome
	htmlValidator: false,
	webp: true,

	autoprefixer: {
		android: 4,
		chrome: 36,
		firefox: 31,
		ie: 10,
		ios: 6,
		opera: 15,
		safari: 7
	},

	sass: {
		style: 'expanded',
		sourcemap: true
	},

	paths: {

		srcPaths: {
			jade: './dev/jade/*.jade',
			scss: 'dev/scss/main.scss',
			js: ['./dev/js/third-party/**/*', './dev/js/partials/**/*', './dev/js/main.*+(js|coffee)'],
			jsLibs: 'dev/js/libs/**/*.js',
			sprite: 'dev/img/sprite/*.png',
			images: ['dev/img/**/*.+(png|jpg)', '!dev/img/sprite/*'],
			font: 'dev/font/**/*.+(woff|woff2|svg|otf|ttf|eot)',
			static: 'dev/static/**/*',
			data: 'dev/data/**/*',
			assets: 'dev/assets/**/*'
		},

		destPaths: {
			html: './production/',
			css: 'production/css/',
			js: './production/js/',
			jsLibs: 'production/js/libs',
			images: 'production/img',
			webp: 'production/img/webp',
			font: 'production/font/',
			static: 'production/',
			data: 'production/data',
			assets: 'production/assets'
		},

		watchPaths: {
			jade: 'dev/jade/*.jade',
			jadePartials: ['dev/jade/partials/*.jade', 'dev/jade/layouts/*.jade', 'dev/jade/blocks/*.jade'],
			scss: 'dev/scss/**/*.scss',
			js: 'dev/js/**/*',
			jsLibs: 'dev/js/libs/**/*',
			fonts: 'dev/font/**/*.+(woff|woff2|svg|otf|ttf|eot)',
			sprite: 'dev/img/sprite/*.png',
			images: 'dev/img/**/*',
			static: 'dev/static/**/*',
			data: 'dev/data/**/*',
			assets: 'dev/assets/**/*'
		}

	}

}
```

Gulp files list.

* <a href="#changeevent">changeEvent</a>
* <a href="#copy">copy</a>
* <a href="#errorhandler">errorHandler</a>
* <a href="#imagemin">imagemin</a>
* <a href="#jade">jade</a>
* <a href="#javascript">javascript</a>
* <a href="#sass">sass</a>
* <a href="#sprite">sprite</a>
* <a href="#tasks">tasks</a>
* <a href="#utils">utils</a>
* <a href="#watch">watch</a>

## changeEvent
```javascript
module.exports = function changeEvent(event) {

	console.log(
		'[watcher] File ' + event.path.replace(/.*(?=assets)/,'') + ' was ' + event.type + ', compiling...'
	);

}
```

## copy

```javascript
var gulp = require('gulp'),
	configs = require('./configs'),
	paths = configs.paths,
	newer = require('gulp-newer');

gulp.task('copyFonts', function() {
	return gulp.src(paths.srcPaths.font)
	.pipe(gulp.dest(paths.destPaths.font));
});


gulp.task('copyLibs', function() {
	return gulp.src(paths.srcPaths.jsLibs)
	.pipe(gulp.dest(paths.destPaths.jsLibs));
});


gulp.task('copyAssets', function() {
	return gulp.src(paths.srcPaths.assets)
	.pipe(gulp.dest(paths.destPaths.assets));
});

gulp.task('copyData', function() {
	return gulp.src(paths.srcPaths.data)
	.pipe(gulp.dest(paths.destPaths.data));
});

gulp.task('copyStatic', function() {
	return gulp.src(paths.srcPaths.static)
	.pipe(gulp.dest(paths.destPaths.static));
});
```

## errorHandler

```javascript
module.exports = function log(error) {

	console.log(("[" + error.name + " in " + error.plugin + "]").red.bold.inverse,
	error.message + "]");

};
```

## imagemin

```javascript
var gulp = require('gulp'),
	newer = require('gulp-newer'),
	imagemin = require('gulp-imagemin'),
	pngquant = require('imagemin-pngquant'),
	webp = require('gulp-webp'),
	configs = require('./configs'),
	gutil = require('gulp-util'),
	paths = configs.paths;


gulp.task('imagemin', function () {
	return gulp.src(paths.srcPaths.images)
		.pipe(newer(paths.destPaths.images))
		.pipe(imagemin({
			progressive: true,
			svgoPlugins: [{removeViewBox: false}],
			use: [pngquant()]
		}))
		.pipe(gulp.dest(paths.destPaths.images))
		.pipe(configs.webp ? webp() : gutil.noop())
		.pipe(configs.webp ? gulp.dest(paths.destPaths.webp) : gutil.noop());
});

gulp.task('imagemin:all', function() {

	return gulp.src(paths.srcPaths.images)
		.pipe(imagemin({
			progressive: true,
			svgoPlugins: [{removeViewBox: false}],
			use: [pngquant()]
		}))
		.pipe(gulp.dest(paths.destPaths.images))
		.pipe(configs.webp ? webp() : gutil.noop())
		.pipe(configs.webp ? gulp.dest(paths.destPaths.webp) : gutil.noop());

});
```

## jade

```javascript
var gulp = require('gulp'),
	jade = require('gulp-jade'),
	newer = require('gulp-newer'),
	log = require('./errorHandler'),
	duration = require('gulp-duration'),
	colors = require('colors'),
	browserSync = require('browser-sync'),
	reload = browserSync.reload,
	configs = require('./configs'),
	isProduction = configs.isProduction,
	paths = configs.paths,
	prettify = require('gulp-html-prettify'),
	notify = require('gulp-notify'),
	htmlvalidator = require('gulp-w3cjs');

gulp.task('jade', function() {
	return gulp.src(paths.srcPaths.jade)
		.pipe(notify('File changed: dev/jade/<%= file.relative %>! Starting Jade.'))
		.pipe(jade()).on('error', log)
		.pipe(duration('Finished jade task in'))
		.pipe(prettify({indent_char: '	', indent_size: 1})).on('error', log)
		.pipe(duration('Finished prettify task in'))
		.pipe(gulp.dest(paths.destPaths.html))
		.pipe(reload({stream: true}))
		.pipe(notify('File created: ' + paths.destPaths.html + '<%= file.relative %>! Jade Finished.'));
});

gulp.task('jadeNewer', function() {
	return gulp.src(paths.srcPaths.jade)
		.pipe(newer('./production/'))
		.pipe(duration('Finished jade task in'))
		.pipe(notify('File changed: dev/jade/<%= file.relative %>! Starting Jade.'))
		.pipe(jade())
		.on('error', log)
		.pipe(prettify({indent_char: '	', indent_size: 1}))
		.pipe(configs.htmlValidator ? htmlvalidator({doctype: 'HTML5', charset: 'utf-8'}) : gutil.noop())
		.pipe(duration('Finished prettify task in'))
		.pipe(gulp.dest(paths.destPaths.html))
		.pipe(reload({stream: true}))
		.pipe(notify('File created: ' + paths.destPaths.html + ' <%= file.relative %>! Jade Finished.'));
});
```

## javascript

```javascript
var gulp = require('gulp'),
	concat = require('gulp-concat'),
	uglify = require('gulp-uglifyjs'),
	jshint = require('gulp-jshint'),
	stylish = require('jshint-stylish'),
	colors = require('colors'),
	gutil = require('gulp-util'),
	notify = require('gulp-notify'),
	isProduction = require('./configs').isProduction;
	duration = require('gulp-duration'),
	log = require('./errorHandler'),
	newer = require('gulp-newer'),
	configs = require('./configs'),
	paths = configs.paths,
	coffee = require('gulp-coffee'),
	coffeelint = require('gulp-coffeelint'),
	gulpif = require('gulp-if');


// Concat all JS files into production/js/main.js
// If coffee disabled
gulp.task('concat', function() {
	return gulp.src(paths.srcPaths.js)
		.pipe(newer(paths.destPaths.js))
		.pipe(gulpif(/[.]coffee$/, coffee()))
		.pipe(gulpif(/[.]coffee$/, coffeelint()))
		.pipe(concat('main.js'))
		.on('error', log)
		.pipe(duration('Finished Concat task in'))
		.pipe(isProduction ? uglify() : gutil.noop())
		.pipe(isProduction ? duration('Finished Uglify task in') : gutil.noop())
		.pipe(gulp.dest(paths.destPaths.js));
});


gulp.task('jshint', function() {

	if ( configs.jshint ) {
		return gulp.src(paths.srcPaths.js)
			.pipe(jshint())
			.pipe(jshint.reporter(stylish));
	} else {
		console.log(('Jshint are disabled. Set variable in configs.js to true.').yellow);
		return;
	}

});
```

## sass

```javascript
var gulp = require('gulp'),
	sass = require('gulp-ruby-sass'),
	browserSync = require('browser-sync'),
	reload = browserSync.reload,
	autoprefixer = require('gulp-autoprefixer'),
	cssmin = require('gulp-cssmin'),
	gutil = require('gulp-util'),
	notify = require('gulp-notify'),
	duration = require('gulp-duration'),
	log = require('./errorHandler'),
	colors = require('colors'),
	configs = require('./configs'),
	configsSass = configs.sass,
	configsAutoprefixer = configs.autoprefixer,
	isProduction = configs.isProduction,
	paths = configs.paths;

gulp.task('sass', function () {
	return gulp.src(paths.srcPaths.scss)
		.pipe(sass({
			style: configsSass.style,
			sourcemap: configsSass.sourcemap,
			sourcemapPath: paths.destPaths.css
		}))
		.on('error', log)
		.pipe(duration('Finished SASS task in'))
		.pipe(autoprefixer({
			// More about browser: https://github.com/postcss/autoprefixer#browsers
			browsers: [
				'Android >= ' + configsAutoprefixer.android,
				'Chrome >= ' + configsAutoprefixer.chrome,
				'Firefox >= ' + configsAutoprefixer.firefox,
				'Explorer >= ' + configsAutoprefixer.ie,
				'iOS >= ' + configsAutoprefixer.ios,
				'Opera >= ' + configsAutoprefixer.opera,
				'Safari >= ' + configsAutoprefixer.safari
			],
			cascade: true
		}))
		.pipe(duration('Finished Autoprefixer task in'))
		.pipe(isProduction ? cssmin() : gutil.noop())
		.pipe(isProduction ? duration('Finished CssMin task in') : gutil.noop())
		.pipe(gulp.dest(paths.destPaths.css))
		.pipe(reload({stream: true}))
		.pipe(notify('File created: ' + paths.destPaths.css + '<%= file.relative %>! SASS Finished.'));
});
```
## sprite

```javascript
var gulp = require('gulp'),
	log = require('./errorHandler'),
	spritesmith = require('gulp.spritesmith'),
	configs = require('./configs'),
	paths = configs.paths;

// Sprite Smith
gulp.task('sprite', function () {
	return gulp.src(paths.scrPaths.sprite).pipe(spritesmith({
		imgName: 'sprite.png',
		cssName: '../../dev/scss/project/_sprite.scss',
		imgPath: '../img/sprite.png'
	}))
	.on('error', log)
	.pipe(gulp.dest(paths.destPaths.images));
});
```
## tasks

```javascript
var gulp = require('gulp'),
	runSequence = require('run-sequence');

gulp.task('default', function(callback) {
	runSequence(
		'clean',
		['jade', 'sass', 'concat', 'copyStuff'],
		'imagemin:all',
		'start',
		'emptyRemove',
		callback
		);
});

gulp.task('build', function(callback) {

	runSequence(
		'clean',
		['jade', 'sass', 'concat', 'copyStuff'],
		'imagemin:all',
		'emptyRemove',
		callback
		);

});

gulp.task('compile', function() {
	gulp.start([
		'jade',
		'sass',
		'concat'
		]);
});


gulp.task('start', function() {

	gulp.start([
		'browser-sync',
		'watch'
		]);

});


gulp.task('copyStuff', function() {

	gulp.start([
		'copyFonts',
		'copyLibs',
		'copyAssets',
		'copyData',
		'copyStatic'
		]);

});
```
## utils

```javascript
var gulp = require('gulp'),
	browserSync = require('browser-sync'),
	reload = browserSync.reload,
	clean = require('gulp-clean'),
	log = require('./errorHandler'),
	configs = require('./configs');


gulp.task('browser-sync', function() {
	browserSync({
		server: {
			baseDir: "."
		}
	});
});



gulp.task('clean', function() {

	return gulp.src('production', {read: false, force: true})
	.pipe(clean())
	.on('error', log);

});


gulp.task('emptyRemove', function() {

	return gulp.src(['production/**/*/empty.gulpkeep', 'production/empty.gulpkeep'], {read: false, force: true})
	.pipe(clean())
	.on('error', log);

});
```

## watch

```javascript
var gulp = require('gulp'),
	changeEvent = require('./changeEvent'),
	watch = require('gulp-watch'),
	configs = require('./configs'),
	paths = configs.paths,
	watchPath = paths.watchPaths;


gulp.task('watch', function () {

	// scss watcher
	watch(watchPath.scss, function (files, cb) {
		gulp.start('sass', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// jade watcher
	watch(watchPath.jade, function (files, cb) {
		gulp.start('jade', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	watch(watchPath.jadePartials, function (files, cb) {
		gulp.start('jade', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// js watcher
	watch(watchPath.js, function (files, cb) {
		gulp.start('concat', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// sprite watcher
	watch(watchPath.sprite, function (files, cb) {
		gulp.run('sprite', 'sass');
	}).on('change', function(event) {
		changeEvent(event)
	});
	// minimage watcher
	watch(watchPath.images, function(files, cb) {
		gulp.start('imagemin', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});

	// copy stuff watcher
	// js libs watcher
	watch(watchPath.jsLibs, function (files, cb) {
		gulp.start('copyLibs', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// fonts watcher
	watch(watchPath.fonts, function (files, cb) {
		gulp.start('copyFonts', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// assets
	watch(watchPath.assets, function (files, cb) {
		gulp.start('copyAssets', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// static
	watch(watchPath.static, function (files, cb) {
		gulp.start('copyStatic', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});
	// static
	watch(watchPath.data, function (files, cb) {
		gulp.start('copyData', cb);
	}).on('change', function(event) {
		changeEvent(event)
	});

});
```