```Apache
RewriteEngine On
RewriteBase /

RewriteCond %{REQUEST_FILENAME} !-f

RewriteRule ^(\w+)/?$ latest/get_latest.php?cat=$1 [L,NC,END]

RewriteRule ^(\w+)/u(?:ser)?/([^/]+)/?$ latest/get_latest.php?cat=$1&user=$2 [L,NC,END]
RewriteRule ^(\w+)/u(?:ser)?/([^/]+)/s(?:earch)?/([^/]+)/?$ latest/get_latest.php?cat=$1&user=$2&q=$3 [L,NC,END]

RewriteRule ^(\w+)/s(?:earch)?/([^/]+)/?$ latest/get_latest.php?cat=$1&q=$2 [L,NC,END]
RewriteRule ^(\w+)/s(?:earch)?/([^/]+)/u(?:ser)?/([^/]+)/?$ latest/get_latest.php?cat=$1&q=$2&user=$3 [L,NC,END]

RewriteRule ^s(?:earch)?/([^/]+)/?$ latest/get_latest.php?q=$1 [L,NC,END]
RewriteRule ^u(?:ser)?/([^/]+)/?$ latest/get_latest.php?user=$1 [L,NC,END]
```