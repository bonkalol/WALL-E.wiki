# Ru

	├── dev								# Исходные файлы
		├── assets						# Дополнительные файлы
			├── docs.md
			├── css
				├── simple_headings.css
		├── data						# .json файлы
			├── data.json
			├── autocomplete.json
		├── font						# Шрифты
			├── OpenSans-reg.woff
			├── OpenSans-reg.woff2
		├── img							# Все картинки
			├── sprite					# все .png файлы из этой папки будут сгенерированы в спрайт
				├── icon1.png
				├── icon2.png
			├── background.png
			├── background@retina.png
		├── jade						# jade исходники ( страницы )
			├── layouts
				├── default.jade
			├── meta					# jade Помощники
				├── configs.jade
				├── mixins.jade
				├── svg-library.jade
				├── variables.jade
			├── partials
				├── footer.jade
				├── head.jade
				├── header.jade
				├── nav.jade
			├── blocks
				├── slider.jade
				├── list.jade
			├── index.jade
		├── js
			├── libs
				├── page_search.js
			├── partials				# Файлы с этой папки будут собраны в main.js
				├── nav.js
				├── slider.js
				├── validation.js
				├── popup.js
				├── ajax.coffee
				├── call.coffee
			├── third-party				# Файлы с этой папки будут собраны в main.js
				├── slick.js
				├── fullpage.js
		├── scss
			├── base					# Ресеты и остальные базовые вещи
				├── _base.scss
				├── _font.scss
				├── _reset.scss
			├── meta					# Sass хелперы
				├── _funcLib.scss
				├── _mixins.scss
				├── _mq.scss
				├── _silent.classes.scss
				├── _variables.scss
			├── project
				├── blocks
					├── _welcome.scss
					├── _list.scss
					├── _slider.scss
				├── components
					_button.scss
				├── cosmetic
					├── _animation.scss
				├── layout
					├── items
						├── _footer.scss
						├── _grid.scss
						├── _header.scss
						├── _nav.scss
					├── _layout.scss
				├── pages
					├── _index.scss
				├── _class.lib.scss
				├── _project.scss
				├── _sprite.scss
			├── third-party
				├── _slick.scss
			├── _config.scss			# Все базовые конфиги
			├── main.scss				# Главный Sass файл
		├── static						# .html файлы, будут скопированы в production/
			├── search.html
			├── cars.html
			├── profile.html
	├── production						# Все собранные исходники
		├── css
			├── main.css				# Скомпилированный Sass
			├── main.css.map
		├── font
			├── OpenSans-reg.woff
			├── OpenSans-reg.woff2
		├── js
			├── libs
				├── page_search.js
			main.js						# Скомпилированный .js/.coffee
		├── img
			├── sprite.png				# Сгенерированный спрайт
			├── background.png
			├── background@retina.png
		├── assets
			├── docs.md
			├── css
				├── simple_headings.css
		├── data
			├── data.json
			├── autocomplete.json
		├── search.html ( from static )
		├── cars.html ( from static )
		├── profile.html ( from static )
		├── index.html ( index.jade )
	├── gulp
		├── gulpconfigs.js
	├── .bowerrc
	├── .gitignore
	├── gulpfile.js
	├── package.json
	├── README.md

# En

	├── dev								# All source files
		├── assets						# Assets files
			├── docs.md
			├── css
				├── simple_headings.css
		├── data						# .json files
			├── data.json
			├── autocomplete.json
		├── font						# Fonts
			├── OpenSans-reg.woff
			├── OpenSans-reg.woff2
		├── img							# All images
			├── sprite					# .png files in this folder will be generated in sprite
				├── icon1.png
				├── icon2.png
			├── background.png
			├── background@retina.png
		├── jade						# Jade source ( pages )
			├── layouts
				├── default.jade
			├── meta					# Helpers
				├── configs.jade
				├── mixins.jade
				├── svg-library.jade
				├── variables.jade
			├── partials
				├── footer.jade
				├── head.jade
				├── header.jade
				├── nav.jade
			├── blocks
				├── slider.jade
				├── list.jade
			├── index.jade
		├── js
			├── libs
				├── page_search.js
			├── partials				# Files from this folder will be concated in main.js
				├── nav.js
				├── slider.js
				├── validation.js
				├── popup.js
				├── ajax.coffee
				├── call.coffee
			├── third-party				# Files from this folder will be concated in main.js
				├── slick.js
				├── fullpage.js
		├── scss
			├── base					# Reset and other base stuff
				├── _base.scss
				├── _font.scss
				├── _reset.scss
			├── meta					# Sass helpers
				├── _funcLib.scss
				├── _mixins.scss
				├── _mq.scss
				├── _silent.classes.scss
				├── _variables.scss
			├── project
				├── blocks
					├── _welcome.scss
					├── _list.scss
					├── _slider.scss
				├── components
					_button.scss
				├── cosmetic
					├── _animation.scss
				├── layout
					├── items
						├── _footer.scss
						├── _grid.scss
						├── _header.scss
						├── _nav.scss
					├── _layout.scss
				├── pages
					├── _index.scss
				├── _class.lib.scss
				├── _project.scss
				├── _sprite.scss
			├── third-party
				├── _slick.scss
			├── _config.scss			# All base configs
			├── main.scss				# Main Sass file
		├── static						# .html files, will be copied in production/
			├── search.html
			├── cars.html
			├── profile.html
	├── production						# All dest files
		├── css
			├── main.css				# Compilied Sass
			├── main.css.map
		├── font
			├── OpenSans-reg.woff
			├── OpenSans-reg.woff2
		├── js
			├── libs
				├── page_search.js
			main.js						# Compilied .js/.coffee
		├── img
			├── sprite.png				# Generated sprite
			├── background.png
			├── background@retina.png
		├── assets
			├── docs.md
			├── css
				├── simple_headings.css
		├── data
			├── data.json
			├── autocomplete.json
		├── search.html ( from static )
		├── cars.html ( from static )
		├── profile.html ( from static )
		├── index.html ( index.jade )
	├── gulp
		├── gulpconfigs.js
	├── .bowerrc
	├── .gitignore
	├── gulpfile.js
	├── package.json
	├── README.md