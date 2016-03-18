# Getting Started

So you think my simple framework is worthy of trying out or plain using? That's
just great! I will try to guide you through basic usage of the framework, from
installing, to writing a simple application.

## Table of Contents
* [1 Installation](#1-installation)
    * [1.1 Nginx + PHP-FPM](#11-nginx--php-fpm)
    * [1.2 Apache](#12-apache--mod_php)

## 1 Installation

This guide assumes that your document root is **/var/www/** and that you will be
installing the framework into this directory.

To install the Framework there is currently only one way possible, and this is
through [composer](https://getcomposer.org/).

When a Release will be made, the whole framework will be packaged into an
archive, for simplified installation. Those archives will be linked in this
file as well. Documentation on how to install from an archive will be added once
a release is made.

To install with composer, you of course need to install it first, and then run
the following commands:
```
cd /var/www/
composer create-project slaxweb/framework install-dir 0.3.*@dev
```

This will begin installation of the latest development snapshot of the Framework
and all it's dependencies into the *install-dir* directory. At the end composer
will ask you if it should remove the VCS directory from the framework. You do
not need to remove it, but it is safe to do so, unless you want to keep all the
commits that were made on the framework itself.

Now all you need to do is configure your webserver. This document provides
sample webserver configurations bellow. If you are not using neither of the
webservers in the example bellow, then configure it so, that the document
root for your application is in the **public/** directory that comes with the
framework.

### 1.1 Nginx + PHP-FPM

This is a sample nginx configuration file, configured to connect to a PHP-FPM
network socket listening on *localhost*, port *9000*.

```
server {
    listen                  *:80;

    server_name             myslaxwebapp.com;
    client_max_body_size    1m;

    root                    /var/www/install-dir/public/;
    index                   index.php index.html index.htm;

    access_log              /var/log/nginx/myslaxwebapp.access.log;
    error_log               /var/log/nginx/myslaxwebapp.error.log;

    location ~ \.php$ {
        set                     $path_info $fastcgi_path_info;
        fastcgi_index           index.php;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        try_files               $uri $uri/ /index.php/$is_args$args;
        include                 /etc/nginx/fastcgi_params;
        fastcgi_pass            127.0.0.1:9000;

        fastcgi_param           SCRIPT_FILENAME $request_filename;
    }
    sendfile off;
}
```

### 1.2 Apache + mod_php

This is a sample VirtualHost configuration file for the Apache 2.4 Web Server.

```
<VirtualHost *:80>
    DocumentRoot        /var/www/install-dir/public
    ServerName          myslaxwebapp.com

    <Directory /var/www/iinsall-dir/public>
        Options         -Indexes +FollowSymLinks
        AllowOverride   All
        Require         all granted
    </Directory>

    LogLevel warn
    ErrorLog            ${APACHE_LOG_DIR}/error.myslaxwebapp.com.log
    CustomLog           ${APACHE_LOG_DIR}/access.myslaxwebapp.com.log combined
</VirtualHost>
```
