## Simple Virtualhost
```
Listen 6009

<VirtualHost *:6009>
    DocumentRoot C:/wamp/www/neuronic/web
   <Directory C:/wamp/www/neuronic/web> 
    AllowOverride All
    Order allow,deny
    Allow from All
    </Directory> 
</VirtualHost>

```

## Virtualhost for Symfony
```
<VirtualHost *:80>
	ServerName DOMINIO.TLD
	ServerAlias www.DOMINIO.TLD

	DocumentRoot /var/www/PROYECTO/web
	<Directory /var/www/PROYECTO/web>
		AllowOverride None
		Order Allow,Deny
		Allow from All

		<IfModule mod_rewrite.c>
			Options -MultiViews
			RewriteEngine On
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^(.*)$ app.php [QSA,L]
		</IfModule>
	</Directory>

	<Directory /var/www/PROYECTO/web/bundles>
		<IfModule mod_rewrite.c>
			RewriteEngine Off
		</IfModule>
	</Directory>

	ErrorLog /var/log/apache2/PROYECTO_error.log
	CustomLog /var/log/apache2/PROYECTO_access.log combined
</VirtualHost>
```