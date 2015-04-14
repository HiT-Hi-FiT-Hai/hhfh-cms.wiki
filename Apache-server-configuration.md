```apache
<VirtualHost *:80>
    DocumentRoot "/www"
    ServerAdmin hjpotter92@iitkgp.ac.in
    LogLevel warn
    <FilesMatch "\.phps$">
        SetHandler application/x-httpd-php-source
    </FilesMatch>
    RewriteEngine On
    RewriteRule ^(.*\.php)s$ $1 [H=application/x-httpd-php-source]
</VirtualHost>

<VirtualHost *:443>
    SSLEngine on
    DocumentRoot "/www"
    ServerAdmin hjpotter92@iitkgp.ac.in
    LogLevel warn
    SSLProtocol -all +TLSv1 +SSLv3
    SSLCertificateFile "/var/ini/public.crt"
    SSLCertificateKeyFile "/var/ini/private.key"
    <FilesMatch "\.phps$">
        SetHandler application/x-httpd-php-source
    </FilesMatch>
    RewriteEngine On
    RewriteRule ^(.*\.php)s$ $1 [H=application/x-httpd-php-source]
</VirtualHost>

<Directory "/www">
    Options Indexes FollowSymLinks
    AllowOverride All
    <RequireAll>
        Require all granted
        Require not ip 10.3.100 144.16.192
    </RequireAll>
    ErrorDocument 403 "Please disable proxies to view content."
    RewriteEngine On
    RewriteRule ^faq/(\w+)/(\d+)/?$ faq.php?code=$1&num=$2 [NC]
    RewriteRule ^logs/(\d{4})/(\d{2})/(\d{2})/?$ logs.php?logdate=$1-$2-$3 [NC,QSD]
</Directory>
```