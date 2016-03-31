When using $locationProvider.html5Mode(true), the site will not allow pasting of urls. 
Without #, the url looks much nicer, but it also requires server side rewrites.
here is apache example:
```
<VirtualHost *:80>
	#ServerName www.example.com
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
	<Directory /var/www/app>
		RewriteEngine on

		# Don't rewrite files or directories
		RewriteCond %{REQUEST_FILENAME} -f [OR]
		RewriteCond %{REQUEST_FILENAME} -d
		RewriteRule ^ - [L]

		# Rewrite everything else to index.html to allow html5 state links
		RewriteRule ^ index.html [L]
	</Directory>
</VirtualHost>
```

then, run:
```
$ sudo a2enmod rewrite
$ sudo /etc/init.d/apache2 restart
```