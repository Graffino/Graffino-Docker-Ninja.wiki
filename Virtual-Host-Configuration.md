Example of Apache Virtual Host Configuration

```apacheconf
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName _name.domain.dev_
    ServerAlias _name.domain.dev_
    DocumentRoot _/path/to/dist/_

    <Directory />
        AllowOverride All
    </Directory>
    <Directory _/path/to/dist_>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Require all granted
    </Directory>
    ErrorLog /var/log/apache2/_name.domain.dev_-error.log
    LogLevel error
    CustomLog /var/log/apache2/_name.domain.dev_-access.log combined
</VirtualHost>


<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    ServerName name.domain.dev
    ServerAlias name.domain.dev
    DocumentRoot _/path/to/dist_

    ProxyPreserveHost On
    ProxyPass / http://localhost:4200/
    ProxyPassReverse / http://localhost:4200/
    SSLProxyEngine on

    SSLEngine on
        SSLCertificateFile _/path/to/certs/cert.pem_
        SSLCertificateKeyFile _/path/to/certs/privkey.pem_

    <Directory />
        AllowOverride All
    </Directory>
    <Directory _/path/to/dist_>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Require all granted
    </Directory>
    ErrorLog /var/log/apache2/_name.domain.dev_-error.log
    LogLevel error
    CustomLog /var/log/apache2/_name.domain.dev_-access.log combined
</VirtualHost>
```