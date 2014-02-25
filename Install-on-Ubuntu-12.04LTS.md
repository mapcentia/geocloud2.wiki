// This is an step-by-step install howto for Ubuntu 12.04LTS. Vim (vi) commands can be change to what ever editor you like.

//Start  
% sudo su

// Optinal. Make vi behave  
% vi /root/.vimrc

// add  
set term=linux

// Add sources to apt-get  
% vi /etc/apt/sources.list

// Add this line  
deb http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu precise main

// Change  
deb http://eu-west-1.ec2.archive.ubuntu.com/ubuntu/ precise main  
// To  
deb http://eu-west-1.ec2.archive.ubuntu.com/ubuntu/ precise main multiverse  
  
% apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 314DF160  
  
% apt-get update  
  
// Install packages  
% apt-get install apache2-mpm-worker libapache2-mod-fastcgi libapache2-mod-fcgid php5-fpm php5 postgis php5-pgsql php5-mapscript php5-curl gdal-bin python-paste python-flup python-imaging git php5-memcache memcached php5-gd python-boto php5-cli unzip postgresql-9.1-postgis-2.0 postgresql-contrib-9.1 php-apc python-software-properties rng-tools  
  
% a2enmod rewrite headers expires include actions fastcgi alias fcgid

// Setup PHP  
% vi /etc/php5/fpm/php.ini  
  
// Add  
extension=php_mapscript.so  
extension=apc.so  

// Clone GC2  
% cd /var/www/  
% git clone https://github.com/mapcentia/geocloud2.git  

// Optional. APC page in web root
% cp /usr/share/doc/php-apc/apc.php.gz /var/www/geocloud2/public/ 
% gunzip /var/www/geocloud2/public/apc.php.gz 
  
% vi /etc/php5/fpm/pool.d/www.conf  

// Delete line  
listen = 127.0.0.1:9000  
// Add line  
listen = /tmp/php5-fpm.sock  

% vi /etc/apache2/sites-enabled/gc2.mapcentia.com  
//add
<pre>  
<VirtualHost *:80>  
   ServerName gc2.mapcentia.com  
   DocumentRoot /var/www/geocloud2  
   CustomLog /var/log/apache2/gc2.mapcentia.com.log combined  
   <FilesMatch "\.(ico|jpg|jpeg|png|gif|js|css|swf)$">  
        ExpiresDefault "access plus 2 day"  
   </FilesMatch>  
   FileETag none  
  Options -Indexes  
   <IfModule mod_fastcgi.c>  
        AddHandler php5-fcgi .php  
        Action php5-fcgi /php5-fcgi  
        Alias /php5-fcgi /usr/lib/cgi-bin/php5-fcgi  
        FastCgiExternalServer /usr/lib/cgi-bin/php5-fcgi -socket /tmp/php5-fpm.sock -pass-header Authorization -idle-timeout 10000  
   </IfModule>  
</VirtualHost>  
</pre>
