**Wordpress setup on digitalocean:**
* Initial server setup (ubuntu 14.04): https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04
* LAMP stack installation: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04
* Wordpress installation: https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-ubuntu-14-04

**References:**
* Omniauth wordpress plugin gem: https://github.com/jwickard/omniauth-wordpress-oauth2-plugin
* Example using above gem: https://github.com/jwickard/omniauth-wordpress-oauth2-plugin-example
* Stackoverflow question link: http://stackoverflow.com/questions/30187433/create-post-in-custom-wordpress-using-oauth2
* Similar question in stackoverflow: http://stackoverflow.com/questions/10194108/wordpress-strategy-for-oauth-2-0
* Omniauth wordpress strategy: https://github.com/elrosa/omniauth-wordpress
* JSON REST API: http://www.sitepoint.com/wordpress-json-rest-api/


#### Check Connection to Wordpress using [rubypress](https://github.com/zachfeldman/rubypress)
```
pry$  wp = Rubypress::Client.new({ host: '127.0.1.1', username:  ENV['USERNAME'], password: ENV['PASSWORD'], path: '/xmlrpc.php' })
pry$ wp.getOptions
``` 