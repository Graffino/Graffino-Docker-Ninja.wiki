Example of Apache Virtual Host Configuration

```apacheconf
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName name.domain.dev
    ServerAlias name.domain.dev
    DocumentRoot /path/to/dist/

    <Directory />
        AllowOverride All
    </Directory>
    <Directory /path/to/dist>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Require all granted
    </Directory>
    ErrorLog /var/log/apache2/name.domain.dev-error.log
    LogLevel error
    CustomLog /var/log/apache2/name.domain.dev-access.log combined
</VirtualHost>


<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    ServerName name.domain.dev
    ServerAlias name.domain.dev
    DocumentRoot /path/to/dist

    ProxyPreserveHost On
    ProxyPass / http://localhost:4200/
    ProxyPassReverse / http://localhost:4200/
    SSLProxyEngine on

    SSLEngine on
        SSLCertificateFile /path/to/certs/cert.pem
        SSLCertificateKeyFile /path/to/certs/privkey.pem

    <Directory />
        AllowOverride All
    </Directory>
    <Directory /path/to/dist>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Require all granted
    </Directory>
    ErrorLog /var/log/apache2/name.domain.dev-error.log
    LogLevel error
    CustomLog /var/log/apache2/name.domain.dev-access.log combined
</VirtualHost>
```