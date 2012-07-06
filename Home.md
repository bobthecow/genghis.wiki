### Apache configuration

Use the supplied `.htaccess` file, or add this to your Apache virtual host config:

```
<IfModule mod_rewrite.c>
    RewriteEngine On
    # RewriteBase /genghis

    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule (.*) genghis.php/$1 [L,QSA]
</IfModule>
```

Uncomment and update the `RewriteBase` directive if you're serving Genghis from a subdirectory.


### nginx configuration

```
server {
    root /var/www/genghis;

    location / {
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/genghis.php;
        fastcgi_param SCRIPT_NAME /genghis.php;
        fastcgi_param PATH_INFO $uri;

        rewrite /genghis.php / permanent;
    }
}
```

Replace `root` with the path to your genghis directory, and replace the `fastcgi_pass` with your own socket or host:port.


### PHP 5.4 built-in web server

```
php -S localhost:8000 genghis.php
```

_Note that this method is available in the `develop` version, or `v1.5.0` when it is released._